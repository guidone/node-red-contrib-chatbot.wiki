This node creates an Invoice to trigger a payment in Telegram. To learn more about Telegram payments [read here](https://core.telegram.org/bots/payments).

In order to start a payment process a **providerToken** is needed: use @BotFather to get a providerToken for a supported payment platform (like Stripe) and set this in the chat bot config [[Telegram Receiver node|Telegram-Receiver-node]].

The `payload` parameter is a unique identifier for the invoice being processed, tipically is your _order-id_ or _cart-id_ and it will be sent back by Telegram when the payment is completed (not to be confused by **Node-RED**'s `message.payload`). 

All the elements of the `Invoice node` supports chat context templating, for example it's possible to set the title of the invoice to `Invoice to {{firstName}} {{lastName}}` and the amount of an item to `{{currentPrice}}` (given that somewhere is defined in the chat context the key _currentPrice_) and the template tokens will be replaced by the actual values.

The _Flexible order_ means that the final prices depends on the shipping method choosen by the user. When this happens the chatbot receives a message with type `invoice-shipping` that should be followed by a response unsing [[Invoice Shipping node|Invoice-Shipping-node]]. If this doesn't happen, then the order will not be finalized.

Available parameters for the `msg.payload`

| Name | Type |Description |
| --- | --- | --- |
| title | string | The title of the invoice |
| description | string | The description of the invoice  |
| description | string | The description of the invoice  |



Answer

```
{ 
  currency: 'EUR',
  total_amount: 1423,
  invoice_payload: 'MY_STRING_PAYLOAD',
  shipping_option_id: 'my_shipping_id',
  order_info: { 
    name: 'Guido Bellomo',
    phone_number: 'a-cell-phone-number',
    shipping_address: { 
      country_code: 'IT',
      state: 'Mi',
      city: 'Milano',
      street_line1: 'Via Di Qua, 12',
      street_line2: '',
      post_code: '20100' 
    } 
  },
  telegram_payment_charge_id: '_',
  provider_payment_charge_id: 'ch_xxxyyyyzzzz' 
} 
```
![Telegram](https://img.shields.io/badge/platform-Telegram-blue.svg?colorB=7cbaea)