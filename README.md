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

**Первый переход с 0.2.2 и более ранних версий.** Старый клиент ещё не проверяет подпись обновления. Скачайте [версию 0.2.3](https://github.com/tulindesign/MailMailMail-pc/releases/tag/v0.2.3) по доверенному каналу, сверьте SHA-256 по независимому источнику и сохраните открытые черновики. Завершите MailMailMail через меню в трее. Замените EXE, сохранив прежние имя файла и папку. При запуске откроется сохранённый профиль.

**Начиная с 0.2.3** откройте «Настройки → Обновления» и нажмите «Проверить». Если доступна новая версия, выберите «Обновить», затем «Перезапустить». Клиент проверяет подпись по встроенному открытому ключу и сверяет SHA-256 скачанного EXE. Он отклоняет неподписанные и изменённые обновления, а также повторную установку старых версий.

По умолчанию клиент проверяет обновления раз в неделю. Можно выбрать раз в месяц (30 дней) или отключить автоматическую проверку.

## Что нового в 0.2.4

- Действия с письмами, черновиками и встречами открываются рядом с кнопкой. Кнопка остаётся выделенной, пока меню открыто.
- В форме встречи выровнены поля, а дату можно выбрать во встроенном календаре.
- Разрешённые ссылки из писем открываются сразу в браузере.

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

С версии 0.2.3 сборки Windows подписаны собственным сертификатом Authenticode. Windows может предупредить о неизвестном издателе. Добавлять сертификат в доверенные корневые центры для работы обновлений не нужно. Отдельную подпись обновления (.sig) клиент получает и проверяет самостоятельно.

При ручной установке сверьте SHA-256 файла с контрольной суммой из доверенного источника. Файл в релизе с расширением .sha256 помогает проверить, что загрузка прошла без ошибок.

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


