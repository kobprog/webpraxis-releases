# Webpraxis – кабинет частной практики

[Сайт проекта](https://webpraxis.ru) · [Последний стабильный релиз](https://github.com/kobprog/webpraxis-releases/releases/latest).

[Начало нового чата](https://github.com/kobprog/webpraxis/blob/main/docs/SESSION_HANDOFF.md) · [Правила канала](AGENTS.md)

## Стабильный выпуск v0.1.19

[v0.1.19](https://github.com/kobprog/webpraxis-releases/releases/tag/v0.1.19) опубликован 14 декабря 2026 года. GitHub подтвердил Latest, `draft=false` и `prerelease=false`. Ревизия приложения `fc253bc431f16eb7a2842904b9fc12199e8be4ae`. Образ `ghcr.io/kobprog/webpraxis@sha256:426709c5c97a0648099ade7351a26257bce5e1c0f14d6479e5c8bb1f82493710`.

| Вложение | Байт | SHA-256 скачанного файла |
| --- | ---: | --- |
| `cabinet.json` | 915 | `7a1e3a5e92d51681216e463bf300215faeb494949c5aac1ff039b666921912bb` |
| `cabinet.json.sig` | 314 | `143099c7db438da392b8cda4bff83547bd59994cea8b4346678565624b40b9f6` |

Манифест совпал с кандидатом kobelev. OpenSSH подтвердил подпись Ed25519 в пространстве `cabinet-release-v1`. Выпуск поддерживает чистую установку. Для обновления `from` пуст, `transition_from` допускает только v0.1.18 с ревизией `1c52de2433f3a6878398b986b81d27ac5c52c282` и контрактом `ed9ba3a98fbfd11a47160d3d48891334540835f52464e589b27a35226d008c79`. Новый контракт `1c6d4c5f37339a2b76db00d349e39b6d2b58dfdd89d7660609a9474d45e6ee4c`. Фактическое обновление проверяется отдельно на каждом сервере.

Для первой установки поставщик передаёт готовый `customer-cabinet.sh` и его SHA-256 по [инструкции кабинета](https://github.com/kobprog/webpraxis/blob/main/installer/README.md#один-установщик-для-всех-кабинетов). В закрытом проекте доступ к файлу есть у поставщика. Заказчик получает файл отдельно. `start-stage.sh` предназначен только для тестовых доменов разработчика. Два архива исходников GitHub не содержат установщик заказчика.

## Предыдущий выпуск v0.1.18

[Версия v0.1.18](https://github.com/kobprog/webpraxis-releases/releases/tag/v0.1.18) открыла схему 17 для чистых установок. Переход с v0.1.17 не предусмотрен.

## Предыдущий выпуск v0.1.17

[Выпуск v0.1.17](https://github.com/kobprog/webpraxis-releases/releases/tag/v0.1.17) опубликован 12 декабря 2026 года по Москве. На 14 декабря тег и оба вложения подтверждены через GitHub. В [журнале выпуска](https://github.com/kobprog/webpraxis/blob/5ca3e01362525dadba4500fd683c05722f4a91c4/docs/STATUS.md#предыдущая-приёмка-и-выпуск) зафиксированы проверка подписи, ревизия `835023ca8cfe1777afa83f8df588cce6c95ad16b` и образ `sha256:717ba0c79d041a5de5b9525b6b7379c1eddcdb99aee84b94abe450a9c4319d83`.

| Вложение | Байт | SHA-256 по данным GitHub |
| --- | ---: | --- |
| cabinet.json | 732 | `c24d6c872f71e4838263ae41352cbc93536bbdcc6243e52c20ab1baac0f0db77` |
| cabinet.json.sig | 314 | `456d9dd4fa7182049639f6d20696774fcf9c3eab27d2bf519a69b1d1ef494d5c` |

Переход с v0.1.16 предусмотрен. Предложение обновления и установку проверяют в каждом кабинете отдельно. Номер v0.1.17 не обозначает схему БД 17. Первый [выпуск новой схемы](https://github.com/kobprog/webpraxis/blob/main/docs/MANAGED_UPDATES.md) предназначен для чистой установки.

## Предыдущий стабильный выпуск v0.1.16

11 декабря 2026 года GitHub вернул [v0.1.16](https://github.com/kobprog/webpraxis-releases/releases/tag/v0.1.16) как latest. Ревизия приложения `46220bd839c5e22c80bdb0955f3a2018b07ca8b5`, digest образа `sha256:271e6db6b0f4571be7da84daffcec6f5651543f731e4f950a5a6257d0f932538`. Оба вложения скачаны, подпись манифеста проверена ключом издателя.

| Вложение | SHA-256 |
| --- | --- |
| cabinet.json | `f82af8d98fa5d1e127c567941287771d06d9f0fef411bdddf1b2fa5719155f14` |
| cabinet.json.sig | `f1e1321c273a99df4d7c55068826b3e0bd0e99d2b8a37ffc7bbb956603f3aaba` |

## Предыдущий стабильный выпуск v0.1.15

10 декабря проверен [релиз v0.1.15](https://github.com/kobprog/webpraxis-releases/releases/tag/v0.1.15), опубликованный как latest. Ревизия `b7fc55836a73019b16b87ac85ac1b29723ee4a3c`, digest образа `sha256:fd8c6941feda78bc31efff43dca63c1b11387f306a0f5f3cb04e4f0eb0a407d4`. Оба файла загружены.

- SHA-256 `cabinet.json` — `50a1f278e701fb3aab8589c7a3cb31881c22a7c362c4dbe3e767a511d556b910`.
- SHA-256 `cabinet.json.sig` — `f89029eca0340d8a8431525cf00172bd1e047096bd6965debd646225ac6a1c99`.

## Предыдущий стабильный выпуск v0.1.14

9 декабря 2026 года опубликован [v0.1.14](https://github.com/kobprog/webpraxis-releases/releases/tag/v0.1.14). Ревизия приложения `e6c79d15342a61889f2638b0c5cba576e7a78b42`, digest проверенного образа `sha256:64e67044c6319840c997aaef026f9381730009b9d16c1db80e3198b6c6de5bb3`.

В каждом выпуске `cabinet.json` содержит версию, ревизию приложения, digest образа и условия перехода. `cabinet.json.sig` содержит подпись исходных байтов манифеста. SHA-256 файлов v0.1.14:

- `cabinet.json`: `61d27fc153c47fb3a3755906aa8a70f818f0d9a6467e0a2b5d59a44adcb22c80`
- `cabinet.json.sig`: `f99fd35afbe245b5ebab07ea73b7e23d897fc19d2c910aa4d9b630176cbd8563`

## История

В [v0.1.7](https://github.com/kobprog/webpraxis-releases/releases/tag/v0.1.7) добавлен встроенный узор переписки «Психология». SHA-256 опубликованного `cabinet.json` – `cbfb4cc54d1f93978ff8e423d165a072c8e1e9d06090f6bb1b75edcaef1fe5a3`.
