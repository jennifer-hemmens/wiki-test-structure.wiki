## Manage orders with Mollie

### Issue refunds

#### About refunds

Provided customers pay for a product using a Mollie payment method, you
can issue refunds straight from your Gambio dashboard. Check out
[Refunds](https://help.mollie.com/hc/en-us/sections/360004838220-Refunds)
in the general Mollie knowledge base for in-depth information on how
Mollie refunds work.

Depending on which API you specified in the settings of a payment
method, you will be able to refund payment for each item in an order
(Orders API) or for the order as a whole (Payments API).

#### Refund with Orders API

If you specified the Orders API in the settings of a payment method, you
will be able to issue a refund for the order as a whole, or for
individual items in the order.

To issue a refund for payments made with the Orders API, follow the
steps below.

Log in to your Gambio dashboard and go to Orders \> Orders.

Click the order number to view the order details.

Scroll down to Mollie Payment Information and click Refunds.

For each item listed, type in the quantity to refund.

Click Refund.

You have issued a full or partial refund for an order.

#### Refund with Payments API

If you specified the Payments API in the settings of a payment method,
you will be able to issue a refund for the order as a whole.

To issue a refund for payments made with the Paymernts API, follow the
steps below.

Log in to your Gambio dashboard and go to Orders \> Orders.

Click the order number to view the order details.

Scroll down to Mollie Payment Information and click Refunds.

(Optional) Change the amount to be refunded.

By default, the Refund amount field will contain the full amount paid.

(Optional) Type in the reason for the refund.

Click Refund.

You have issued a partial or full refund for an order.

### Send payment request

If an order has been created but the customer concerned did not pay, you
can generate a payment link from your Gambio dashboard's order details
page and send it to your customer. The link will direct them to the
checkout page of the order concerned, where they can pay.

Log in to your Gambio dashboard and go to Orders \> Orders.

Click the order number to view the order details.

Scroll down to Mollie Payment Information and click Payment link.

A popup appears with a payment link that you can copy and send to your
customer.

You have generated a payment link that you can use to request your
customer to pay for an order.

### Manage shipments

If you want to receive shipping updates from Mollie, make sure you
specify the [Orders
API](https://docs.mollie.com/reference/v2/orders-api/overview) in your
payment method settings.

When you use the [Orders
API](https://docs.mollie.com/reference/v2/orders-api/overview), Mollie
adds information on shipments to its regular payment information. The
information provided shows you which items in an order have been
shipped, and which still have to be shipped. You can also send partial
shipments that haven't been sent yet.

Log in to your Gambio dashboard and go to Orders \> Orders.

Click the order number to view the order details.

Scroll down to the Mollie Payment Information section and click the
Shipments button.

If there are any partial shipments that you want to send, type in the
Carrier, Tracking code andTracking URL, and click Submit shipment.

You see a list of the shipped and unshipped items, and, if relevant, you
have initiated partial shipments.

### View Mollie notifications

To view Mollie notifications, follow the steps below.

Log in to your Gambio dashboard and go to Modules\> Modules-Center.

Select Mollie from the module list and click Edit.

Scroll down to the Notifications section of the page.

You see a list of the notifications that your Gambio shop has received
from Mollie.