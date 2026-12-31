<p align="center">
  <img src="docs/images/mail-dark.png" width="920" alt="MailMailMail для Windows в тёмной теме">
</p>

<h1 align="center">MailMailMail PC</h1>

<p align="center">
  Почта, календарь и встречи Exchange в отдельном Windows-приложении.<br>
  Нативные окна, стеклянные поверхности и быстрые действия рядом с письмом.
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

## Что это

MailMailMail PC — почтовый клиент для Windows с письмами, календарём, приглашениями на встречи и просмотром вложений. Интерфейс рассчитан на большие экраны и использует отдельные окна для письма, встречи и файла.

Приложение подключается к Exchange напрямую. Отдельный сервер MailMailMail для работы клиента не нужен.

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
- Стеклянные панели, ghost-селекты и адаптивные плитки встречи.
- Уведомления Windows, трей и быстрый переход к письму.
- Кэш локального интерфейса и файловые превью без отправки данных на сторонний сервер приложения.

## Как выглядит

<table>
  <tr>
    <td width="55%" valign="top">
      <img src="docs/images/meeting-wide.png" alt="Широкое окно встречи с датой, Контур Толк и ответом">
      <p><strong>Окно встречи.</strong> Дата, подключение и ответ раскладываются по содержимому.</p>
    </td>
    <td width="45%" valign="top">
      <img src="docs/images/meeting-answer.png" alt="Меню выбора ответа на приглашение">
      <p><strong>Ответ на приглашение.</strong> Варианты ответа и галочка в одном стеклянном меню.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="docs/images/contact-popover.png" alt="Поповер контакта рядом с организатором встречи">
      <p><strong>Контакт рядом с человеком.</strong> Написать, скопировать адрес, найти письма и изменить VIP-статус.</p>
    </td>
    <td valign="top">
      <img src="docs/images/mail-dark.png" alt="Письма и навигация MailMailMail в тёмной теме">
      <p><strong>Почта и навигация.</strong> Папки, письма, календарь и файлы собраны в одном окне.</p>
    </td>
  </tr>
</table>

## На чём сделано

| Слой | Технология | Роль |
| --- | --- | --- |
| Приложение | Rust | Логика клиента, синхронизация, кэш и окна |
| UI | egui и eframe | Нативные окна и отрисовка интерфейса Windows |
| Дизайн-система | `mail-design` | Токены цветов, типографика, иконки и Liquid Glass-поверхности |
| Почта и календарь | Exchange EWS / ActiveSync | Письма, встречи, ответы и вложения |
| Windows-интеграция | WinHTTP, трей и Windows Notifications | Сетевые запросы, уведомления и фоновые сценарии |
| Хранилище | Локальный профиль приложения | Настройки, очередь действий и кэш превью |

Клиент обращается к Exchange напрямую по HTTPS. MFA и корпоративные политики остаются на стороне Exchange и организации. Для уведомлений используется Windows Notification Center, а для фоновой работы — значок в системном трее.

## Репозитории

- [MailMailMail-pc](https://github.com/tulindesign/MailMailMail-pc) содержит публичные сборки и установочные файлы.
- [MailMailMail-pc-dev](https://github.com/tulindesign/MailMailMail-pc-dev) содержит исходный код, дизайн-систему и историю разработки.

## Проверка файла

SHA-256 опубликованного установщика находится в описании каждого релиза и в таблице файлов релиза.

<details>
<summary>Сборка из исходников</summary>

Для разработки нужен Rust с Windows toolchain и установленными зависимостями проекта.

```powershell
cargo build --release --bin mailmailmail
```

Для локального запуска демоданных используется отдельная сборка Glass Lab.

```powershell
cargo run --release --features glass-lab --bin mailmailmail
```

Полный исходный код и тесты находятся в [dev-репозитории](https://github.com/tulindesign/MailMailMail-pc-dev).

</details>

## Лицензия

См. файлы и условия в [dev-репозитории](https://github.com/tulindesign/MailMailMail-pc-dev).
