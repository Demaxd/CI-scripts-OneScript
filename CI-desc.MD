1. Структура репозитория ci-templates

ci-templates/
├── README.md                        # документация: как подключить, все переменные-переключатели
├── CHANGELOG.md
│
├── templates/                       # подключаемые GitLab CI шаблоны
│   ├── full-pipeline.yml            # «всё в одном» — его подключают расширения
│   ├── base.yml                     # workflow, stages, default, якоря/базовые job
│   ├── version.yml                  # вычисление и подстановка версии
│   ├── build.yml                    # EDT → XML → .cfe
│   ├── checks.yml                   # syntax-check, compat-check, (sonar — задел)
│   ├── tests.yml                    # yaxunit, smoke (vanessa automation)
│   ├── publish.yml                  # публикация .cfe в Generic Package Registry
│   └── deploy.yml                   # deploy-test, deploy-prod
│
├── scripts/                         # oscript-скрипты (кроссплатформенно Win/Astra)
│   ├── version/
│   │   ├── resolve-version.os       # SemVer из тега / dev-версия из CI_PIPELINE_IID
│   │   └── apply-version.os         # подстановка в Configuration.mdo EDT-проекта
│   ├── build/
│   │   ├── edt-export.os            # 1cedtcli: src (EDT) → build/xml
│   │   ├── compile-cfe.os           # v8runner: build/xml → build/out/<name>.cfe
│   │   └── compile-cf.os            # v8runner: build/xml → build/out/<name>.cf
│   ├── checks/
│   │   ├── syntax-check.os
│   │   └── compat-check.os          # применение к эталонной типовой ИБ
│   ├── deps/
│   │   └── resolve-deps.os          # чтение dependencies.json, скачивание .cfe из Registry
│   ├── deploy/
│   │   ├── deploy.os                # оркестратор: цикл по базам из deploy-targets.json
│   │   ├── check-restruct.os        # нужна ли реструктуризация
│   │   └── session-lock.os          # блокировка/разблокировка сеансов и рег.заданий (deployka)
│   └── common/
│       ├── registry.os              # работа с GitLab Package Registry (upload/download)
│       ├── compile_config.os        # общая логика сборки .cfe и .cf
│       └── logging.os
│
├── config/
│   ├── packagedef                   # зависимости oscript-пакетов (vanessa-runner, deployka)
│   └── defaults.json                # дефолты: версия платформы, таймауты, пути
│
└── examples/                        # что копирует себе репозиторий расширения
    ├── .gitlab-ci.yml               # тонкий файл подключения
    └── ci-config/
        ├── dependencies.json
        └── deploy-targets.json
2. Как выглядит репозиторий расширения (vanessa-bootstrap + наши добавки)

my-extension/
├── src/cfe/МоёРасширение/           # исходники EDT-проекта расширения
├── features/                        # smoke-сценарии Vanessa Automation  ← эталон
├── tests/                           # тесты YAxUnit                      ← эталон
├── tools/JSON/vrunner.json          # настройки vrunner                  ← эталон
├── fixtures/, lib/, doc/            #                                    ← эталон
├── env.json                         # параметры ИБ/платформы             ← эталон
├── build.cmd / build.sh и пр.       # локальные команды                  ← эталон
├── ci-config/
│   ├── dependencies.json            # ← наша добавка
│   └── deploy-targets.json          # ← наша добавка
└── .gitlab-ci.yml                   # ← тонкий, 10 строк

3. Тонкий .gitlab-ci.yml расширения
yaml

include:
  - project: '1c/ci-templates'        # путь к репо шаблонов в вашем GitLab
    ref: 'v1'                          # закрепляемся на стабильной ветке/теге шаблонов
    file: 'templates/full-pipeline.yml'

variables:
  EXTENSION_NAME: "МоёРасширение"      # имя расширения = имя каталога в src/cfe
  # ── переключатели стадий (при необходимости) ──
  # DISABLE_SYNTAX_CHECK: "true"
  # DISABLE_COMPAT_CHECK: "true"
  # DISABLE_UNIT_TESTS: "true"
  # DISABLE_SMOKE: "true"
  # DISABLE_DEPLOY_TEST: "true"
