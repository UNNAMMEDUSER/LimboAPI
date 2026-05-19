# Где в LimboAPI отправляется `Registry data` клиенту и как это работает

Ниже — короткий разбор по коду именно этого репозитория.

## 1) Точка отправки `Registry data` клиенту

Главная точка — класс `LimboImpl`:

- Подготовка конфигурационных пакетов с registry:
  - `refresh()` собирает `configPackets`.
  - Для `1.20.2–1.20.3` используется `createRegistrySyncLegacy(...)`.
  - Для `1.20.5+` используется `createRegistrySyncModern(...)`.
- Отправка клиенту происходит в `spawnPlayerLocal(...)`:
  - когда соединение в `CONFIG` state, вызывается `connection.delayedWrite(this.configPackets);`

Итого: registry-пакеты формируются заранее в `configPackets`, а затем отправляются клиенту в момент конфигурационной фазы подключения.

---

## 2) Как устроено формирование registry

## 2.1 Legacy путь (Minecraft 1.20.2–1.20.3)

Метод `createRegistrySyncLegacy(ProtocolVersion version)`:

1. Создаёт `JoinGamePacket` через `createJoinGamePacket(version)`.
2. Берёт из него весь registry NBT: `join.getRegistry()`.
3. Кодирует этот `CompoundBinaryTag` в `ByteBuf` через `ProtocolUtils.writeBinaryTag(...)`.
4. Оборачивает результат в `RegistrySyncPacket` и возвращает его.

То есть в legacy варианте отправляется **один цельный NBT registry blob**.

## 2.2 Modern путь (Minecraft 1.20.5+)

Метод `createRegistrySyncModern(PreparedPacket packet, ProtocolVersion from, ProtocolVersion to)`:

1. Берёт `join.getRegistry()` как контейнер всех registry.
2. Идёт по каждому ключу (`minecraft:damage_type`, `minecraft:worldgen/biome` и т.д.).
3. Для каждого registry берёт:
   - `type`
   - список `value` (элементы с `id`, `name`, `element`).
4. Строит массив по индексам `id` (очень важно: порядок и непрерывность по id).
5. Если есть «дыры» в id, добавляет `limboapi_padding_<id>` с шаблонным `element`.
6. На каждый registry формирует отдельный `RegistrySyncPacket`:
   - `writeString(type)`
   - `writeVarInt(count)`
   - для каждого entry: `writeString(name)`, `writeBoolean(hasElement)`, `writeBinaryTag(element)`.

Почему так: новый протокол CONFIG state ожидает синхронизацию registry **по типам и записям**, а не одним монолитным тегом, как в старом варианте.

---

## 3) Где формируется исходный `join.getRegistry()`

`JoinGamePacket` наполняется в `createJoinGamePacket(...)`, где собирается `registryContainer`:

- dimension registry
- biome registry
- chat_type
- damage_type
- и другие версии-специфичные registry (painting_variant, trim_material, instrument и т.д.)

В конце через `REGISTRY_FIELD.invokeExact(joinGame, registryContainer.build())` registry кладётся в `JoinGamePacket`.

Это и есть «источник истины», который потом сериализуется либо legacy, либо modern методом.

---

## 4) Как это переносить на Java в другом проекте

Ниже практический шаблон (чисто Java-логика):

1. **Собери модель registry** (в памяти):
   - `Map<String, RegistryType>` где ключ типа `minecraft:worldgen/biome`.
   - `RegistryType` содержит entries с полями `id`, `name`, `elementNbt`.

2. **Сделай 2 сериализатора по версии протокола**:
   - `encodeLegacyRegistrySync(...)` для 1.20.2–1.20.3
   - `encodeModernRegistrySync(...)` для 1.20.5+

3. **Legacy сериализация**:
   - берёшь готовый `CompoundTag` всего registry
   - пишешь его как NBT в payload `RegistrySyncPacket`.

4. **Modern сериализация**:
   - отдельно для каждого registry type;
   - выравниваешь массив по `id`;
   - заполняешь пропуски padding-элементами;
   - пишешь: `type`, `count`, список `(name, hasElement, elementNBT)`.

5. **Отправка в правильной фазе протокола**:
   - сначала переход в `CONFIG` state;
   - затем все registry sync пакеты;
   - затем `FinishedUpdatePacket` (или аналог конца конфигурации);
   - после этого переход к PLAY-логике.

---

## 5) Минимальный Java-псевдокод для modern-варианта

```java
void sendModernRegistrySync(Connection c, ProtocolVersion v, CompoundTag fullRegistry) {
    for (String key : fullRegistry.keySet()) {
        CompoundTag reg = fullRegistry.getCompound(key);
        String type = reg.getString("type");
        ListTag values = reg.getList("value"); // элементы: {id, name, element}

        List<Entry> indexed = new ArrayList<>();
        Entry first = null;

        for (Tag t : values) {
            CompoundTag e = (CompoundTag) t;
            int id = e.getInt("id");
            while (indexed.size() <= id) indexed.add(null);
            Entry entry = new Entry(e.getString("name"), e.getCompound("element"));
            indexed.set(id, entry);
            if (first == null) first = entry;
        }

        for (int i = 0; i < indexed.size(); i++) {
            if (indexed.get(i) == null) {
                indexed.set(i, new Entry("padding_" + i, first.element()));
            }
        }

        ByteBuf buf = alloc();
        writeString(buf, type);
        writeVarInt(buf, indexed.size());
        for (Entry e : indexed) {
            writeString(buf, e.name());
            buf.writeBoolean(e.element() != null);
            if (e.element() != null) {
                writeNbt(buf, v, e.element());
            }
        }

        c.write(new RegistrySyncPacket(buf));
    }
}
```

---

## 6) На что обратить внимание при переносе

- **Версии протокола**: нельзя смешивать wire-format 1.20.3 и 1.20.5+.
- **Порядок/индексы id**: клиент ожидает консистентный список; «дыры» ломают декод.
- **NBT кодек**: использовать тот же формат (endianness, varint, framing), что ждёт конкретный клиент.
- **Состояния протокола**: registry нужно отправлять в CONFIG phase.
- **Размер и буферы**: не забыть освобождать/реюзать `ByteBuf` (если Netty).

---

## 7) Коротко по файлам в этом репо, которые смотреть первыми

1. `plugin/src/main/java/net/elytrium/limboapi/server/LimboImpl.java`
   - `refresh()` — подготовка `configPackets`
   - `createRegistrySyncLegacy(...)`
   - `createRegistrySyncModern(...)`
   - `spawnPlayerLocal(...)` — фактическая отправка `configPackets`
   - `createJoinGamePacket(...)` — построение исходного registry

Если хочешь, следующим шагом могу сделать отдельный «порт-шаблон» в виде готового Java-класса `RegistrySyncEncoder.java` (с интерфейсами `NbtWriter`/`ProtocolWriter`), который можно сразу вставить в твой проект.
