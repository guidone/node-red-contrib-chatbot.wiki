This node creates an Invoice to trigger a payment in Telegram. To learn more about Telegram payments [read here](https://core.telegram.org/bots/payments).

In order to start a payment process a **providerToken** is needed: use @BotFather to get a providerToken for a supported payment platform (like Stripe) and set this in the chat bot config [[Telegram Receiver node|Telegram-Receiver-node]].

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