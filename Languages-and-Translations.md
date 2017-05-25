## Adding new languages to Casebox

Before translations for new languages can be added, you need to add the language to the Casebox configuration.

You can register new languages globally by adding them to the `config` table of the main database `cb__casebox`.

### Step 1: Add language to list of available languages

The languages available to Casebox are store in the `value` column of the config row with `param='language'` as comma-separated list of alpha-2 language codes:

```sql
SELECT value FROM `config` WHERE `param`='languages';
```
The result is something similar to `en,fr`

To add a language, simply append it's code to the comma separated string. For instance to add Spanish:

```sql
UPDATE `config` SET `value`= CONCAT(value, ',es') WHERE `param`='languages';
```
The new value would be `en,fr,es`.

### Step 2: Add configuration for added language

Each language also has it's own row in the `config` table with param name `language_$lg` (where `$lg` is the alpha-2 code of the language).

The value of the config is as serialized JSON object used for localization:
```json
{
  "name": "Spanish",
  "locale": "es_ES",
  "long_date_format": "%j %F %Y",
  "short_date_format": "%d.%m.%Y",
  "time_format": "%H:%i"
}
```
So to add configuration for the Spanish language:

```sql
INSERT INTO `config` (`param`, `value`) VALUES ('language_es',  
  '{"name":"Spanish","locale":"es_ES","long_date_format":"%j %F %Y","short_date_format":"%d.%m.%Y","time_format":"%H:%i"}');
```

***
**Note**: You can also add core-specific language config in the core's database `config` table using the same steps.
***

## Adding translations for the Casebox UI

Translations for the text used in the Casebox UI are stored in the `translations` table of the `cb__casebox` database (core-specific translations are in the similarly-named table in the core's database).

Each row has translations of the same text and each language has its own column. A script is used to import translations from a CSV file.

### Step 1: Add language column to `translations` table

The `translations` table has, among others, a `name` column and column for each language, using the language's alpha-2 code as the name. Let's say our installation already has English and French, our table will have columns:
```
id,pid,name,en,fr,...
```

If we want to add the Spanish language, we add column `es`:
```sql
ALTER TABLE `translations` ADD `es` VARCHAR(250) AFTER `fr`;
```

## Adding translations for arbitrary objects