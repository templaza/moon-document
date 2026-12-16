---
sidebar_position: 29
---

# Contact Form

The **Contact Form Widget** adds a form where visitors can send you a message. It asks for the first name, last name, email address, an optional phone number and the message. Messages are sent by email to the **support contact** of your Moodle site.

## Before you start

Moon sends the messages to the support contact, so check that it is set:

1. Go to **Site administration → Server → Support contact**.
2. Enter the **Support email** (and **Support name**) that should receive the messages.
3. Make sure Moodle can send email (**Site administration → Server → Email**).

## How to add the widget

1. Open the **Layout Builder** of your Moon theme and edit a layout, for example your contact page.
2. Click **Add Element** in the column where you want the form.
3. Select **Contact Form** (in the **Utility** widgets).
4. Configure the widget and click **Save changes**.

## Contact form

| Setting | Description |
| --- | --- |
| **Title** | The name of the widget in the Layout Builder. |
| **Show phone field** | Adds a phone number field to the form. On by default. |
| **Phone is required** | Makes the phone number required. On by default. |
| **Message placeholder** | The hint shown in the empty message field. Default: `Enter a question, feedback or suggestions...` |
| **Button text** | The text of the submit button. Default `Submit`. |
| **Success message** | The text shown after the message has been sent. Leave it empty to use the default text. |
| **Show as card** | Shows the form inside a card with a border and padding. On by default. |

The form checks the required fields and the email address before it is sent, and it includes a hidden field that helps stop spam bots.

The **Design**, **Animation** and **Visibility** tabs are the same for all widgets. See [Layout Builder](../layout-builder/layout-builder.md#element-settings).

:::tip
Combine it with the [Contact info](./contact-info.md) and [Contact map](./contact-map.md) widgets to build a complete contact page.
:::
