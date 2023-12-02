# Stage 1
## User Stories

1. As a customer, I can exchange my cash to get Monero.
2. As a customer, I can provide a QR code to safely transmit my wallet address.
3. As a customer, I can generate a fresh wallet using the machine to get started with cryptocurrency.
4. As an operator, I can configure the exchange rate to protect myself against volatile market conditions.
5. As an operator, I can query the records of past transactions to do accounting.
6. As an operator, I can install third party plugins to extend the functionality of the ATM (eg. for localization and Know-Your-Customer procedures).
7. As an operator, I can fetch the rates of nearby machines to protect myself from arbitrage.
8. As an operator, I can automatically adjust the rate based on cash liquidity to simulate market activity (encourage customer to provide the lack of liquidity).
9. As an operator, I can fetch exchange rates from several resources to prevent price anomalies.
10. As a customer, I can get a receipt of my activity on the ATM to claim a refund.

## GUI Wireframe
This step is optional but I think we can provide the Figma project for the user story #1.

# Stage 2
## Use Cases by Template
As we illustrated in https://github.com/monero-atm/atm-web/wiki/Stage-4. Need only two filled in.

### QR code encoded wallet transmission
![](https://s3.hedgedoc.org/demo/uploads/c4c8c662-89be-4f47-b9c9-4410f86dc62b.png)

### Deposit Cash in Exchange of Monero
![](https://s3.hedgedoc.org/demo/uploads/e64acdde-0c8d-4249-aada-b95c249724a1.png)

## Activity Diagrams
### QR code encoded wallet transmission
#### Basic
![](https://s3.hedgedoc.org/demo/uploads/7348aae0-fcb0-4bd6-961b-90ab472d52fe.png)

#### Alternate
Describing "Timeout" scenario.

![](https://s3.hedgedoc.org/demo/uploads/fd518a3b-7d10-4e1e-a60a-35a7550d79d2.png)

#### Exceptional

Describing invalid QR and URI flows. This graph also includes previous scenarios.

![](https://s3.hedgedoc.org/demo/uploads/caa3cc81-14c7-49a8-b3c8-b4225b0a7d0e.png)

### Deposit Cash in Exchange of Monero
#### Basic
![](https://s3.hedgedoc.org/demo/uploads/6120ebfa-5692-4391-b7f9-8795282f55dd.png)

#### Alternate
Describing "QR code shortcut". 
![](https://s3.hedgedoc.org/demo/uploads/a14585f0-85f8-44a8-8e14-2d622d3d88b1.png)

#### Exceptional
Alternate flow + all exceptions.
![](https://s3.hedgedoc.org/demo/uploads/c9db4130-b6da-4df4-a384-925af04ea992.png)

