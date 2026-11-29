# GuardAurora 1.1 — «Что нового» для App Store

Тексты для поля **What's New in This Version** в App Store Connect (лимит 4000 символов).

## Русский

Новое в версии 1.1:

• Сирена. Громкий сигнал даже в беззвучном режиме, мигающий экран на полной яркости — чтобы привлечь внимание людей рядом.
• Ложный звонок. Выберите, кто «позвонит» и когда, — будет повод отойти или закончить неприятный разговор.
• «Проводи меня». Таймер на дорогу домой: если не отметитесь «Я на месте», телефон напомнит и предложит написать близким, где вы.
• Контакты из телефонной книги. Доверенного человека теперь можно выбрать из контактов iPhone, без ручного ввода.
• Быстрые действия. Нажмите и удерживайте иконку приложения: SOS, сирена и ложный звонок — в одно касание.
• Тёмная тема по настройке iPhone.
• Удобнее для всех: подписи VoiceOver, более крупные кнопки, поддержка крупного шрифта.

Как и раньше: без регистрации, данные хранятся только на устройстве, звонит и отправляет сообщения только сам пользователь.

## English

New in 1.1:

• Siren. A loud alarm that plays even in silent mode, with a flashing screen at full brightness to get attention from people nearby.
• Fake call. Pick who "calls" and when — a reason to step away or end an uncomfortable conversation.
• Walk me home. A timer for the way home: if you don't tap "I'm here", your phone reminds you and offers to text your people where you are.
• Contacts from your phone. Choose a trusted person from your iPhone contacts instead of typing them in.
• Quick actions. Touch and hold the app icon for SOS, siren and fake call in one tap.
• Dark mode that follows your iPhone setting.
• Easier for everyone: VoiceOver labels, larger buttons, support for larger text.

As before: no sign-up, your data stays on your device, and only you place calls or send messages.

## Қазақша

1.1 нұсқасында жаңа:

• Сирена. Дыбыссыз режимде де қатты дабыл және толық жарықтықта жыпылықтайтын экран — айналадағылардың назарын аудару үшін.
• Жалған қоңырау. Кім және қашан «қоңырау шалатынын» таңдаңыз — кетуге немесе жағымсыз әңгімені аяқтауға сылтау болады.
• «Шығарып сал». Үйге жолға арналған таймер: «Мен жеттім» деп белгі қоймасаңыз, телефон еске салып, жақындарға орныңызды жазуды ұсынады.
• Телефон кітапшасынан контактілер. Сенімді адамды енді iPhone контактілерінен таңдауға болады.
• Жылдам әрекеттер. Қолданба белгішесін басып тұрыңыз: SOS, сирена және жалған қоңырау — бір түртумен.
• iPhone баптауы бойынша қараңғы тақырып.
• Барлығына ыңғайлы: VoiceOver жазбалары, үлкенірек түймелер, үлкен қаріпті қолдау.

Бұрынғыдай: тіркелусіз, деректер тек құрылғыда сақталады, қоңырауды да, хабарламаны да тек пайдаланушының өзі жібереді.

## Перед отправкой на проверку

- В App Store Connect создать версию **1.1.0** (версия в `app.json` — `1.1.0`, номер сборки EAS поднимает сам).
- В «Конфиденциальность приложения» ответы не меняются: контакты, координаты, журнал и таймер хранятся только на устройстве и не передаются разработчику.
- Скриншоты можно оставить старые; лучше добавить один с рядом «Сирена / Ложный звонок / Проводи меня».
- В заметках для проверяющего (App Review Notes) можно написать: «Siren, fake call and the walk-me-home timer work entirely on the device. Contacts are chosen with the system contact picker; only the picked contact's name and number are stored locally.»
