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

## Screenshots:

![](https://hedgedoc.digilol.net/uploads/620f5e14-2494-4009-8cdd-245eba45b4a6.png)
### **OR**
![](https://hedgedoc.digilol.net/uploads/45f59368-8be9-457f-9fc4-3bc07a078112.png)
### **AFTER**
![](https://hedgedoc.digilol.net/uploads/eac9009e-f4e5-4f7e-87e5-159b554537a4.png)
### **OR**
![](https://hedgedoc.digilol.net/uploads/0146bb4b-f113-423f-9b06-a086fa9ea0cc.png)
### **AFTER**
![](https://hedgedoc.digilol.net/uploads/1c089e6d-6747-4923-9a26-e97534c2aa81.png)
### **AFTER**
![](https://hedgedoc.digilol.net/uploads/d09c47e3-1bfb-4b82-89e7-aaa175958bca.png)
### **OR**
![](https://hedgedoc.digilol.net/uploads/095c15bf-bb78-4fed-aa7f-9a0abb82b474.png)


### Admin Panel
#### Live demo: https://atm-admin.metronero.com/
#### Gallery:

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

![](https://hedgedoc.digilol.net/uploads/17bedc55-a8ce-4c00-baa5-3738208e954f.png)

#### Alternate
##### Describing "Timeout" scenario.

![](https://hedgedoc.digilol.net/uploads/f273f837-2863-4c5b-ae06-382e5f6595e1.png)

#### Exceptional

##### Describing invalid QR and URI flows. This graph also includes previous scenarios.

![](https://hedgedoc.digilol.net/uploads/181c0c3a-cd5c-44e0-b6d4-2ff801f91fbf.png)

### Deposit Cash in Exchange of Monero
#### Basic

![](https://hedgedoc.digilol.net/uploads/a6658055-dda5-4425-b963-60d083741004.png)

#### Alternate
##### Describing "QR code shortcut". 

![](https://hedgedoc.digilol.net/uploads/ef16bf6e-6116-4ace-b9de-807c542c5cf0.png)

#### Exceptional
##### Alternate flow + all exceptions.

![](https://hedgedoc.digilol.net/uploads/5bdb4129-fc83-435a-9e7a-2c84efd96967.png)

# Stage 3
## Activity Diagram

![](https://hedgedoc.digilol.net/uploads/33864966-a612-464c-88c8-cb17572e0aaa.png)


# Stage 4
## Functional Requirements

![](https://hedgedoc.digilol.net/uploads/1b3b7c01-6b0a-49fa-a7a1-f49bd2c43f87.png)

![](https://hedgedoc.digilol.net/uploads/9fa17fe2-f4e8-4b1a-a958-21e8b8201265.png)

![](https://hedgedoc.digilol.net/uploads/b32e8eaa-175f-43a3-baf2-69caa960c61b.png)

![](https://hedgedoc.digilol.net/uploads/764eb722-8d6e-4b04-9763-d38d38bed7de.png)

![](https://hedgedoc.digilol.net/uploads/8400fb0b-579e-4e6f-9067-c53e960d26a3.png)

![](https://hedgedoc.digilol.net/uploads/166a70bc-e458-4022-88bf-c04a0d2cbcb1.png)

![](https://hedgedoc.digilol.net/uploads/ad8fbfd7-1e30-44e3-b640-c93502f1a31b.png)

![](https://hedgedoc.digilol.net/uploads/fe383949-d35f-40a4-9239-4a58030a98fa.png)

![](https://hedgedoc.digilol.net/uploads/1f3b183c-d805-4c8e-b0cf-be3aabff60ba.png)

![](https://hedgedoc.digilol.net/uploads/83a2d1f8-fca7-4177-ba55-ebc995b73a73.png)


## Non-functional Requirements

![](https://hedgedoc.digilol.net/uploads/77c60fc9-d181-42e4-a088-414bf335933c.png)

![](https://hedgedoc.digilol.net/uploads/56c8e798-9d45-42df-9ecb-ac7fe01f0e42.png)

![](https://hedgedoc.digilol.net/uploads/b5f1c825-eadf-428d-83b7-1e0811426768.png)

![](https://hedgedoc.digilol.net/uploads/7e103b7e-eb79-4b78-81c2-a32cf38e341c.png)

