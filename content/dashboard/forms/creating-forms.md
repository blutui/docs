---
title: 'Creating Forms'
description: 'How to create forms '
---

## Introduction

The forms tab can be found in the navigation menu on the right hand side of the Dashboard landing page. When clicking on this tab, you will be redirected to a new page where you will find any of your sites form submissions on the panel on the right hand side of the page (where the navigation menu was prior). Clicking into these forms will allow you to see the individual form submissions.

![Form Introduction](https://cdn.blutui.com/uploads/assets/UI-2/forms-ui.png)

## Create Form

To create a new form, click the `Create form` button at the bottom of the left hand side panel. A prompt will appear that will ask you to fill out the name of the form, the form handle and the default HTML template your form will use.

The name of the form is what the user will see & the handle is the unique identifier. When referring to the template - this is what is used to drive the look and feel of the form. Your template is created by your agency.

Once you have filled these fields out, click `create form` and you're ready to go.

![Form Introduction](https://cdn.blutui.com/uploads/assets/UI-2/form-create-ui.png)

## Form Settings

Form settings can be found near the top right hand corner of the page. Clicking on this button allows you to see the individual form fields.

### Right Hand Panel

The right hand panel has the following four sections:

| Name                | Description                                                                                          |
| ------------------- | ---------------------------------------------------------------------------------------------------- |
| Template            | The form template is created by your agency. This will determine the way the form looks and behaves. |
| Send submissions to | Here you will enter the primary address to receive form submissions via email.                       |
| Carbon copy         |
| Blind copy          |

## Captcha

A captcha protects your forms from spam and abuse by checking that each submission comes from a person, not a bot. Blutui supports Google reCAPTCHA v2 and v3, hCaptcha, Cloudflare Turnstile and Friendly Captcha. We recommend using one wherever possible.

To set it up, go to `Settings` then click the `Forms` button. Choose a `Captcha provider`, add the `Site key` and `Secret key` from that provider's dashboard (Friendly Captcha calls the secret key an `API key`), then hit the Save button. For reCAPTCHA v3 you can also set a `Minimum score`.

The captcha widget must also be added to your form templates with the [`captcha`](/canvas/functions/captcha) function. Your agency can do this if requested. See [How do I add a captcha to a form?](/guides/add-captcha-to-a-form) for a step-by-step guide.
