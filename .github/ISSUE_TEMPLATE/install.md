name: Не запускается или антивирус блокирует
about: Проблема с запуском PC-check.exe
labels: поддержка
body:
  - type: input
    id: os
    attributes:
      label: Версия Windows
      placeholder: Windows 11 Pro 24H2, 64-bit
    validations:
      required: true
  - type: input
    id: gpu
    attributes:
      label: Видеокарта
      placeholder: NVIDIA GeForce RTX 3060
  - type: textarea
    id: problem
    attributes:
      label: Что происходит
      description: что показывает программа, какой текст ошибки
    validations:
      required: true
  - type: textarea
    id: checks
    attributes:
      label: Что уже проверено
      value: |
        - размер архива 385 734 байта, SHA-256 из CHECKSUMS.txt совпадает
        - запускал(а) двойным щелчком из распакованной папки
        - папка не «только для чтения»
  - type: textarea
    id: log
    attributes:
      label: Строки из gputest.log
      description: из папки рядом с PC-check.exe — последние строки
