<h1 align="center">MailMailMail PC</h1>

<p align="center">
  Почта, календарь и встречи Exchange в отдельном Windows-приложении.
</p>

<p align="center">
  <a href="https://github.com/tulindesign/MailMailMail-pc/releases/latest/download/MailMailMail-windows.exe"><img src="https://img.shields.io/badge/%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C-Windows%20EXE-0A84FF?style=for-the-badge&logo=windows&logoColor=white" alt="Скачать для Windows"></a>
  <a href="https://github.com/tulindesign/MailMailMail-pc/releases"><img src="https://img.shields.io/badge/%D0%92%D1%81%D0%B5%20%D1%80%D0%B5%D0%BB%D0%B8%D0%B7%D1%8B-4A4A4A?style=for-the-badge&logo=github&logoColor=white" alt="Все релизы"></a>
</p>

<p align="center">
  <a href="https://github.com/tulindesign/MailMailMail-pc-dev"><strong>Исходный код</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/tulindesign/MailMailMail-pc/issues"><strong>Сообщить о проблеме</strong></a>
</p>

<p align="center">
  <img src="docs/images/mailmailmail-desktop.png" width="100%" alt="MailMailMail на рабочем столе Windows">
</p>

## Что это

MailMailMail PC — почтовый клиент для Windows с письмами, календарём, приглашениями на встречи и просмотром вложений. Приложение подключается к Exchange напрямую. Отдельный сервер MailMailMail для работы клиента не нужен.

## Скачать и запустить

1. Откройте страницу [последнего релиза](https://github.com/tulindesign/MailMailMail-pc/releases/latest).
2. Скачайте `MailMailMail-windows.exe`.
3. Сверьте [контрольную сумму](#проверка-файла) и перенесите EXE в отдельную папку, доступную для записи только вам.
4. Запустите файл. Установка и права администратора не требуются.
5. В настройках выберите «Подключить Exchange». Проверьте адрес сервера, введите данные ящика и пройдите MFA, если этого требует организация.

<p align="center">
  <a href="https://github.com/tulindesign/MailMailMail-pc/releases/latest/download/MailMailMail-windows.exe"><img src="https://img.shields.io/badge/%E2%86%93%20%D0%A1%D0%BA%D0%B0%D1%87%D0%B0%D1%82%D1%8C%20MailMailMail-windows.exe-0A84FF?style=for-the-badge&logo=windows&logoColor=white" alt="Скачать MailMailMail для Windows"></a>
</p>

## Возможности

- Письма Exchange с группировкой по перепискам, поиском, фильтрами и вложениями.
- Календарь с неделей, днём, встречами и отдельным окном события.
- Приглашения на встречу с действиями «Принять», «Возможно» и «Отклонить».
- Отдельные окна для письма, ответа, встречи и просмотра файла.
- Markdown-подобное форматирование, ссылки и просмотрщик содержимого письма.
- Windows-уведомления, системный трей и быстрый переход к письму.
- Локальный профиль настроек, очередь действий и кэш превью.

## Скриншоты

<p align="center">
  <img src="docs/images/mailmailmail-window.png" width="100%" alt="Письмо MailMailMail в окне Windows">
</p>

<p align="center">
  <img src="docs/images/mailmailmail-calendar.png" width="100%" alt="Календарь MailMailMail в окне Windows">
</p>

<p align="center">
  <img src="docs/images/mailmailmail-meeting.png" width="58%" alt="Встреча MailMailMail в отдельном окне Windows">
</p>

## На чём сделано

| Слой | Технология | Роль |
| --- | --- | --- |
| Приложение | Rust | Логика клиента, синхронизация, кэш и окна |
| UI | egui и eframe | Отрисовка интерфейса и отдельных окон Windows |
| Почта и календарь | Exchange EWS / ActiveSync | Письма, встречи, ответы и вложения |
| Windows-интеграция | WinHTTP, трей и Windows Notifications | Сетевые запросы, уведомления и фоновые сценарии |
| Хранилище | Локальный профиль приложения | Настройки, очередь действий и кэш превью |

Клиент обращается к Exchange напрямую по HTTPS. MFA и корпоративные политики остаются на стороне Exchange и организации. Для уведомлений используется Windows Notification Center, а для фоновой работы — системный трей.

## Обновления из приложения

В основной сборке откройте «Настройки → Обновления» и нажмите «Проверить» рядом с номером версии. Если есть новая версия, нажмите «Обновить». Клиент сверит SHA-256 скачанного EXE по данным GitHub. По команде «Перезапустить» он заменит файл в той же папке и откроет приложение с сохранённым профилем.

Начиная с 0.2.2 автоматическая проверка выполняется раз в неделю по умолчанию. В настройках можно выбрать раз в месяц (30 дней) или отключить проверку. Версия 0.2.1 также может скачать 0.2.2 из приложения. Для более ранних версий скачайте EXE со страницы релиза.

## Обновление до 0.2.0

Закройте предыдущую версию. Перед обновлением завершите отправку писем и сохраните важные локальные черновики. При первом успешном сохранении клиент обновит формат хранилища. Старые версии не смогут открыть обновлённый профиль.

- Почта и пароль шифруются отдельно. Ключи защищены Windows DPAPI для текущего пользователя.
- Для подключения требуются TLS 1.2 или выше и проверка отзыва сертификатов. Если проверка недоступна, обратитесь к администратору Exchange.
- Подробности уведомлений и кнопки ответа скрыты по умолчанию. Настройку можно изменить в разделе «Уведомления и трей».
- Для просмотра PDF, старых документов Office в формате OLE и HEIC используется отдельный процесс с ограниченными правами.
- При переходе по ссылке клиент показывает домен. Перед сохранением потенциально опасного вложения или передачей через меню Windows «Поделиться» клиент запрашивает подтверждение.

## Репозитории

- [MailMailMail-pc](https://github.com/tulindesign/MailMailMail-pc) содержит публичные сборки и установочные файлы.
- [MailMailMail-pc-dev](https://github.com/tulindesign/MailMailMail-pc-dev) содержит исходный код и историю разработки.

## Проверка файла

Сборки Windows распространяются без цифровой подписи. Сверьте результат команды с SHA-256 в описании релиза или в файле `MailMailMail-windows.exe.sha256`.

```powershell
Get-FileHash .\MailMailMail-windows.exe -Algorithm SHA256
```

<details>
<summary>Сборка из исходников</summary>

Для разработки нужен Rust с Windows toolchain и установленными зависимостями проекта.

```powershell
cargo build --release --bin mailmailmail
```

Для локального запуска демоданных используется Glass Lab.

```powershell
cargo run --release --features glass-lab --bin mailmailmail
```

Полный исходный код и тесты находятся в [dev-репозитории](https://github.com/tulindesign/MailMailMail-pc-dev).

</details>

## Лицензия

См. файлы и условия в [dev-репозитории](https://github.com/tulindesign/MailMailMail-pc-dev).


