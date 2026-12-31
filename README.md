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

## Скачать и установить

1. Откройте страницу [последнего релиза](https://github.com/tulindesign/MailMailMail-pc/releases/latest).
2. Скачайте `MailMailMail-windows.exe`.
3. Запустите файл и следуйте шагам Windows.
4. Откройте MailMailMail из меню «Пуск».
5. Введите адрес Exchange, пароль и пройдите MFA, если его требует организация.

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

## Репозитории

- [MailMailMail-pc](https://github.com/tulindesign/MailMailMail-pc) содержит публичные сборки и установочные файлы.
- [MailMailMail-pc-dev](https://github.com/tulindesign/MailMailMail-pc-dev) содержит исходный код и историю разработки.

## Проверка файла

SHA-256 опубликованного установщика находится в описании каждого релиза и рядом с файлом релиза.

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


