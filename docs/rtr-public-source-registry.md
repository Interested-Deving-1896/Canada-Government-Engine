# Canadian Real-Time Rail public-source registry

This registry is a public-source research aid for Canada Government Engine. It separates national payment-system sources from provider-specific consumer product guidance and third-party compatibility observations.

| Source | Authority class | Use | Limit |
|---|---|---|---|
| [Payments Canada — Real-Time Rail](https://www.payments.ca/systems-services/payment-systems/real-time-rail-payment-system) | System operator | Rail status, system overview, participant context | Not a consumer eligibility guarantee or developer API specification |
| [Payments Canada — KOHO's vision for Canada's RTR](https://www.payments.ca/kohos-vision-canadas-real-time-rail-and-financial-inclusion) | System operator publication | Context on KOHO's contribution/role | Commentary is not an API contract |
| [KOHO — Real-Time Rail transfers](https://help.koho.ca/en_us/what-are-real-time-rail-transfers-rknHE0s6Me) | Provider product documentation | Consumer-facing transfer features, eligibility and limitations | Does not establish universal institution support or a public developer API |
| [KOHO public GitHub organization](https://github.com/kohofinancial) | Provider-controlled public code presence | Repository discovery only | Public repositories do not establish a supported banking API |
| [PrivSec compatibility report #889](https://github.com/PrivSec-dev/banking-apps-compat-report/issues/889) | Third-party device/app observation | Historical compatibility observation | Not provider certification; NFC was not tested |

## Participant and settlement distinctions

The Payments Canada participant directory identifies KOHO Financial Inc. (institution number 706) as an indirect settlement participant. Do not collapse the rail operator, participant, settlement agent, consumer application, and partner/developer channel into one role. The exact settlement agent should remain unknown unless a current authoritative source identifies it.

## Data and action boundaries

- Public sources only; attach source URL, access date, effective date when known, and freshness warning.
- Do not collect account/transit/institution numbers belonging to customers, credentials, balances, transactions, or personal financial data.
- Do not initiate, cancel, reverse, or reconcile transfers.
- Do not create accounts, file legal documents, or represent this project as an official government or Payments Canada service.
- No financial advice or eligibility determination. Route provider-specific questions to current provider documentation.
