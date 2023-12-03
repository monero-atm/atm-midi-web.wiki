# Stage 1
## User Stories

1. As a customer, I can exchange my cash to get Monero. **Acceptance criteria:**
* The user is presented with the amount pre-exchange.
* The amount is sent to user wallet.
* Post-exchange payment proof is provided in QR code.
2. As a customer, I can provide a QR code to safely transmit my wallet address. **Acceptance criteria:**
* ATM decodes Monero URI scheme.
* ATM error checks.
3. As a customer, I can generate a fresh wallet using the machine to get started with cryptocurrency. **Acceptance criteria:**
* Valid wallet secret key generation.
* Secret key is encoded in seed mnemonics and presented to the user.
4. As an operator, I can configure the exchange rate to protect myself against volatile market conditions. **Acceptance criteria:**
* Configuration panel option "Configure exchange rate".
5. As an operator, I can query the records of past transactions to do accounting. **Acceptance criteria:**
* Export transaction history button that downloads a csv export.
6. As an operator, I can install third party plugins to extend the functionality of the ATM (eg. for localization and Know-Your-Customer procedures). **Acceptance criteria:**
* In program code, hooks available for registration pre address input stage.
* Price localization plugin system.
* Language localization plugin system (i18n).
7. As an operator, I can fetch the rates of nearby machines to protect myself from arbitrage. **Acceptance criteria:**
* Opt-in mesh network where ATM operators can share prices.
* Panel to query prices from mesh network.
8. As an operator, I can automatically adjust the rate based on cash liquidity to simulate market activity (encourage customer to provide the lack of liquidity). **Acceptance criteria:**
* Dynamic pricing algorithm for buy/sell price adjustment.
* The price offered for sell must be feasible when cash liquidity is plenty, and vise versa.
9. As an operator, I can fetch exchange rates from several resources to prevent price anomalies. **Acceptance criteria:**
* Rate fetching from at least 5 different centralized exchanges.
10. As a customer, I can get a receipt of my activity on the ATM to claim a refund. **Acceptance criteria:**
* "Refund button" to trigger the flow.
* Digital receipt (QR code) preparation.
* Physical receipt printing.
11. As an operator, I can change the FIAT currency in the settings to be able to exchange the local currency. **Acceptance criteria:**
* Currency can be set in the settings
* Cents, floating points and shortenings must be appropriate.


## GUI Wireframe
### ATM interface

https://www.figma.com/file/EoVJtWNybbd5o5HVKvxqZU/Monero-ATM?type=design&node-id=0%3A1&mode=design&t=GgF2YUjOURBZ41Le-1
Screenshot:
![](https://hedgedoc.digilol.net/uploads/7b9daa89-2e5f-4781-9da6-e2a176760fc5.png)

### Admin Panel
Live demo: https://atm-admin.metronero.com/
Gallery:
![](https://hedgedoc.digilol.net/uploads/97fa39a2-dd09-4a61-a033-6589e8c7bdb3.png)
![](https://hedgedoc.digilol.net/uploads/70061737-42f1-4498-9854-63aede9db745.png)
![](https://hedgedoc.digilol.net/uploads/3129f5a9-9008-4a80-9a95-397aab8a27d3.png)


# Stage 2
## Use Cases by Template
As we illustrated in https://github.com/monero-atm/atm-web/wiki/Stage-4.

### QR code encoded wallet transmission
![](https://s3.hedgedoc.org/demo/uploads/c4c8c662-89be-4f47-b9c9-4410f86dc62b.png)

### Deposit Cash in Exchange of Monero
![](https://s3.hedgedoc.org/demo/uploads/e64acdde-0c8d-4249-aada-b95c249724a1.png)

## Activity Diagrams
### QR code encoded wallet transmission
#### Basic
![](https://hedgedoc.digilol.net/uploads/f13d729a-69f4-42f8-85d9-f524460558ba.png)

#### Alternate
Describing "Timeout" scenario.
![](https://hedgedoc.digilol.net/uploads/9e5af002-ee80-44f5-8cb0-797eb72148d2.png)

#### Exceptional

Describing invalid QR and URI flows. This graph also includes previous scenarios.

![](https://hedgedoc.digilol.net/uploads/13699030-6e3c-4e21-a89c-f6b4c50b155f.png)

### Deposit Cash in Exchange of Monero
#### Basic
![](https://hedgedoc.digilol.net/uploads/535ed3a9-c4d3-4c3a-9535-a830b8385779.png)

#### Alternate
Describing "QR code shortcut". 
![](https://hedgedoc.digilol.net/uploads/f2ab36e2-f6d0-401f-a7b5-3e61624e4863.png)

#### Exceptional
Alternate flow + all exceptions.
![](https://hedgedoc.digilol.net/uploads/bf88a159-a662-4134-b50b-1cae78c86926.png)

# Stage 3
## Activity Diagram
![](https://hedgedoc.digilol.net/uploads/108de216-f415-46e4-8697-5f818c08b0c2.png)

# Stage 4
## Functional Requirements


## Non-functional Requirements


