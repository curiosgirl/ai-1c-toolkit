# Выгрузка конфигурации Конфигуратором

Формат иерархической выгрузки конфигурации в файлы. Именно его использует репозиторий, если в корне лежит `Configuration.xml`, а объекты описаны файлами `<Тип>/<Имя>.xml`.

## Как узнать формат

| Признак | Выгрузка Конфигуратора | EDT |
|---|---|---|
| Корень конфигурации | `Configuration.xml` | `Configuration.mdo` или `src/Configuration.mdo` |
| Объект | `Catalogs/Имя.xml` | `Catalogs/Имя/Имя.mdo` |
| Модуль объекта | `Catalogs/Имя/Ext/ObjectModule.bsl` | `Catalogs/Имя/ObjectModule.bsl` |
| Форма | `Catalogs/Имя/Forms/ИмяФормы.xml` и `Forms/ИмяФормы/Ext/Form.xml` | `Forms/ИмяФормы/Form.form` |
| Модуль формы | `Forms/ИмяФормы/Ext/Form/Module.bsl` | `Forms/ИмяФормы/Module.bsl` |

Модули `.bsl` в обоих форматах похожи. Формат определяют файлы метаданных, а не код.

## Структура объекта

```text
Configuration.xml
ConfigDumpInfo.xml
Catalogs/
  ИнформационныеБазы.xml
  ИнформационныеБазы/
    Ext/ObjectModule.bsl
    Ext/ManagerModule.bsl
    Forms/ФормаЭлемента.xml
    Forms/ФормаЭлемента/Ext/Form.xml
    Forms/ФормаЭлемента/Ext/Form/Module.bsl
Documents/
InformationRegisters/
Enums/
CommonModules/
  ТрекерОшибок.xml
  ТрекерОшибок/Ext/Module.bsl
Subsystems/
  ТрекерОшибок.xml
HTTPServices/
Roles/
  РазборОшибок.xml
  РазборОшибок/Ext/Rights.xml
```

Новый объект регистрируется в `Configuration.xml`, в блоке `ChildObjects`, элементом своего типа: `<Catalog>Имя</Catalog>`, `<Document>Имя</Document>`, `<InformationRegister>Имя</InformationRegister>`.

Объект включается в подсистему в файле `Subsystems/Имя.xml`:

```xml
<xr:Item xsi:type="xr:MDObjectRef">Catalog.ИнформационныеБазы</xr:Item>
```

## UUID в выгрузке

В XML выгрузки UUID хранятся так:

- атрибут `uuid` у объекта, реквизита, табличной части, формы, команды;
- элементы `<xr:TypeId>` и `<xr:ValueId>` внутри `<xr:GeneratedType>`.

Каждый такой UUID должен быть уникален по всей выгрузке. Нельзя копировать UUID соседнего объекта вместе с файлом.

`ConfigDumpInfo.xml` повторяет идентификаторы объектов. В проверку дубликатов он не входит: совпадение с UUID объекта здесь ожидаемо. Конфигуратор перезаписывает этот файл при следующей выгрузке. Если объект добавлен правкой исходников без новой выгрузки, недостающие записи дописываются в том же виде, что у соседних строк.

Запись объекта:

```xml
<Metadata name="Catalog.ИнформационныеБазы" id="UUID-объекта" configVersion="0000000000000000000000000000000000000000"/>
```

`id` совпадает с `uuid` объекта. У модуля `id` равен `uuid` объекта и числовому суффиксу, который уже используется в этой выгрузке: в иерархической выгрузке модуль объекта обычно `uuid.0`, модуль менеджера `uuid.3`. Реквизиты, формы и команды тоже получают свои записи, с `id` равным их `uuid`.

## Формы

Дескриптор формы лежит в `Forms/ИмяФормы.xml`. Раскладка лежит в `Forms/ИмяФормы/Ext/Form.xml`, модуль - в `Forms/ИмяФормы/Ext/Form/Module.bsl`.

В `Ext/Form.xml` у элементов есть числовой `id`, уникальный внутри этой формы. Это не UUID метаданных.

Обработчик события должен быть указан в `Ext/Form.xml` и объявлен в модуле формы.

## Проверка

```bash
python skills/edt-metadata/scripts/check_uuid_duplicates.py .
```

Скрипт сам находит `.xml` выгрузки и пропускает `ConfigDumpInfo.xml`.
