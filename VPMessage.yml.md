This file is usable by all plugins that use the VanillaPlus api. You'll find everything you need to configure everything related to messages in this file.

Starting with the message components, understanding what this is is essential for the use of the plugin because it is used for everything that supports translation. It should not be confused with the messages that are intended to be sent to the player. 

# Message Components

As I said, message components are meant to be translatable but also, as their name indicates, to be components of the messages and in general will be used for the majority of the texts used by my plugins.

## COMPONENTS_SETTINGS

Here you will find the parameters related to the message components.

##### `LANG`

This is the code of the main language used by the server, if not set will be `en_GB`.

`
LANG: en_GB
`

<details> 
  <summary>Supported language</summary>

| Language name | Language code |
|---------------|---------------|
|AFRIKAANS|af_ZA|
|ARABIC|ar_SA|
|ARMENIAN|hy_AM|
|BAHASA_INDONESIA|id_ID|
|BULGARIAN|bg_BG|
|CATALAN|ca_ES|
|CHINESE_SIMPLIFIED|zh_CN|
|CHINESE_TRADITIONAL|zh_TW|
|CROATIAN|hr_HR|
|CZECH|cs_CZ|
|DANISH|da_DK|
|DUTCH|nl_NL|
|ENGLISH|en_GB|
|ENGLISH_AUSTRALIAN|en_AU|
|ENGLISH_CANADIAN|en_CA|
|ESPERANTO|eo_EO|
|ESTONIAN|et_EE|
|FINNISH|fi_FI|
|FRENCH|fr_FR|
|FRENCH_CANADIAN|fr_CA|
|GALICIAN|gl_ES|
|GEORGIAN|ka_GE|
|GERMAN|de_DE|
|GREEK|el_GR|
|HEBREW|he_IL|
|HUNGARIAN|hu_HU|
|ICELANDIC|is_IS|
|ITALIAN|it_IT|
|JAPANESE|ja_JP|
|KOREAN|ko_KR|
|LITHUANIAN|lt_LT|
|LATVIAN|lv_LV|
|MALTI|mt_MT|
|NORWEGIAN|nb_NO|
|PIRATE_SPEAK|en_PT|
|POLISH|pl_PL|
|PORTUGUESE|pt_PT|
|ROMANIAN|ro_RO|
|RUSSIAN|ru_RU|
|SERBIAN|sr_SP|
|SLOVENIAN|sl_SI|
|SPANISH|es_ES|
|SPANISH_ARGENTINEAN|es_AR|
|SPANISH_MEXICO|es_MX|
|SPANISH_URUGUAY|es_UY|
|SPANISH_VENEZUELA|es_VE|
|SWEDISH|sv_SE|
|THAI|th_TH|
|TURKISH|tr_TR|
|UKRAINIAN|uk_UA|
|VIETNAMESE|vi_VI|
*************
</details>

##### `IS_FLAT`

This option allows you to disable translation files, if this option is enabled, you don't have to configure anything else here.

`
IS_FLAT: false
`

##### `LANG_LIST`

All the additional languages on your server. If you don't want translation you can remove this.

```
LANG_LIST:
 - fr_FR
```

##### `USE_DEFAULT_PATH`

Boolean value, default is true. This option allows the use of default translation paths for certain message components.

`
USE_DEFAULT_PATH: true
`

## COMPONENTS_LIST

Here you can configure message components that can be reused later. These are aliases, so you can use the name of the message component instead of its location. This feature is disabled if the translation is flat. Key can only have latin alphanumeric character, - or _ up to 128 character.

```
COMPONENTS_LIST:
 #This way, if we use WELCOME as a value for a message component in another configuration file, it will redirect to `FORMAT.WELCOME`.
 WELCOME: FORMAT.WELCOME
```