name: Тест идёт странно или вердикт удивил
about: GPU/RAM тест, отчёты и вердикт ГОДЕН/ТОРГ/НЕ БРАТЬ
labels: поддержка
body:
  - type: input
    id: gpu
    attributes:
      label: Видеокарты и память
      placeholder: RTX 2060 6 ГБ + 4×16 ГБ DDR4 G.SKILL
    validations:
      required: true
  - type: textarea
    id: test
    attributes:
      label: Какой тест запускали и с какими настройками
      placeholder: стресс GPU 10 мин, VRAM 2 цикла; RAM 11 ГБ, 2 прохода
    validations:
      required: true
  - type: textarea
    id: expected
    attributes:
      label: Что смущает
      description: temperatures, троттлинг, ошибки VRAM, вердикт и т.п.
    validations:
      required: true
  - type: textarea
    id: report
    attributes:
      label: Фрагмент отчёта
      description: gpustest_report_*.txt — интересные строки
