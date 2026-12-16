# CheckThatPhone

Phone validation API for US and Canadian numbers. Each lookup runs a live carrier dip and returns the carrier, line type, VoIP detection by carrier, ported flag and routing number, a recent deactivation date, whether the line can take a text, and where the number was issued. Optional TCPA litigator and free state do-not-call checks run in the same call. Free plan: 500 lookups a month.

**[checkthatphone.com](https://checkthatphone.com)** · **[API docs](https://checkthatphone.com/docs)** · **[Pricing](https://checkthatphone.com/pricing)**

## Official SDKs

| Language | Install | Repo |
| --- | --- | --- |
| Node.js | `npm install checkthatphone` | [checkthatphone-node](https://github.com/CheckThatPhone/checkthatphone-node) |
| Python | `pip install checkthatphone` | [checkthatphone-python](https://github.com/CheckThatPhone/checkthatphone-python) |

Both are zero-dependency, typed, MIT-licensed, and cover the lookup and every optional check.

```js
import CheckThatPhone from 'checkthatphone';

const client = new CheckThatPhone(process.env.CHECKTHATPHONE_API_KEY);
const result = await client.lookup('2125550100', { checks: ['litigator', 'dnc_state'] });

result.number.line_type;     // "mobile"
result.carrier?.name;
result.sms.line_can_receive;
```

Also available on the [Apify](https://apify.com/checkthatphone/phone-validator) and [RapidAPI](https://rapidapi.com/checkthatphone/api/checkthatphone) marketplaces.
