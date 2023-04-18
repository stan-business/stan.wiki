# Stan Connect & Stan Pay Specs

Specs for developping Stan Connect & Stan Pay extension for any architecture using Stan Public API.

# Glossary

**Account** : this is the Stan account that possess API credentials for Stan Connect and Stan Pay

**Merchant** : this is the maintainer of the Website

**Order** : this is the order created by the User in the Website

**Stan App** : this is the application providing Stan services to customers 

**Stan Connect** : this is the extension allowing User to connect into the Website

**Stan Connect Link** : this is the link that triggers the authorization process, it is displayed as a button

**Stan Pay** : this is the gateway extension that implements the payment with Stan

**Stan Service** : this is the backend services of Stan

**Stan User Agent** : Stan App sets a custom user-agent in order to identify when the User is browsing the Website using Stan App. Example of user-agent `Mozilla/5.0 (Linux; Android 12; XQ-AT51 Build/58.2.A.7.93; wv) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/108.0.5359.128 Mobile Safari/537.36 StanApp/1.0.0-128017 (WebView)`

**User** : this is a user browsing the Website using Stan App

**Website** : this is the website where Stan Connect and Stan Pay are implemented

# Stan Connect integration

The User **MUST** have access to a generated link pointing to `https://api.stan-app.fr/v1/oauth/auth` 
The link **MUST** includes the following URI queries :
- response_type=code
- scope=openid email phone profile address
- client_id=connect_client_id
- state=abcdef9
- redirect_uri=redirect_uri

Where `connect_client_id` is the the Stan Connect client ID found in the [Account](https://compte.stan-app.fr).
And where the `redirect_uri` is the URI where the User will be redirected after doing a Stan Connect.

Note : `state` can be any alphanumerical string of at least 8 chars length, this is to protect requests.
Note 2 : this link will trigger a modal in Stan App, if you click on it while in a browser it will do nothing. If by clicking on it you're redirected to a page displaying a JSON with an error message, something is missing in the configuration (see Stan Configuration section).

[See the documentation](https://doc.stan-app.fr/#create-an-authorization-request)

## Redirect URI

The `redirect_uri` is where a User will be redirected after authorizing a request.
The following queries will be set to the `redirect_uri` lets say the `redirect_uri` is `https://mywebsite.fr` :
- code=123abc
- state=abcdef9

Where `state` is the provided `state` in the generated Stan Connect link

The Website implements the logic of the `redirect_uri` , it is where users info will be fetched.

### Create an access token

By calling the `redirect_uri` Stan Service creates a `code` that is the secret key to fetch User information.

With this `code` the Website **MUST** first create an access token.

```
POST /v1/oauth/token
Host: api.stan-app.fr
Content-Type: application/json

{
	"code": "123abc",
	"client_id": "connect_client_id",
	"client_secret": "connect_client_secret",
	"grant_type": "authorization_code",
	"scope": "openid email phone profile address"
}
```

It returns :
```
HTTP/2 200
Host: api.stan-app.fr
Content-Type: application/json

{
	"access_token": "jtabc...==1",
	"token_type": "Bearer",
	"expires_in": 3600
}
```

[See the documentation](https://doc.stan-app.fr/#create-an-access-token)

### Access User information

With the returned `access_token` the Website can fetch User Information as the following :

```
POST /v1/sessions/users
Host: api.stan-app.fr
Authorization: Bearer jtabc...==1
```

It returns :
```
HTTP/2 200
Host: api.stan-app.fr
Content-Type: application/json

{
	"oauth_connect_id": "e937da55-77d0-4d44-9835-3d48c8678256",
	"sub": "6e341821-d5e1-4e64-a7d8-f14d2bf55471",
	"given_name": "John",
	"family_name": "Doe",
	"email": "john.doe@stan-app.fr",
	"phone": "+33612345678,
	"shipping_address": {
		"firstname": "John",
		"lastname": "Doe",
		"street_address": "9 St Market",
		"street_address_line_2": "111",
		"locality": "Paris",
		"zip_code": "75008",
		"country": "FR",
		"region": ""
	}
}

```

[See the documentation](https://doc.stan-app.fr/#get-user-39-s-infos)

## Stan Connect UI

The Stan Connect Link **MUST** be a button.

[[https://raw.githubusercontent.com/stan-business/stan/main/img/stan_connect_stan_pay/stan_connect_button.png|alt=Stan Connect Button]]

The text **MUST** be `Se connecter avec Stan`.
The logo **MUST** appear to the left.
The logo **MUST** be implemented in raw SVG using `<svg></svg>`

[Here is the SVG of the icon, please copy the source code of this SVG](https://uploads-ssl.webflow.com/6244c80f2415f9499e3eb441/643e5dd369a5c486f5a20015_stan_icon.svg)

### Positions in the Website

Stan Connect Link **MUST** appear in the login page when the User is not logged in.
- It **MUST** appear at the top
- It **MUST** be on top of a text `— Ou se connecter manuellement —`

[[https://raw.githubusercontent.com/stan-business/stan/main/img/stan_connect_stan_pay/stan_connect_login.png|alt=Stan Connect in Login Page]]

Stan Connect Link **MUST** appear in the checkout page where the User fills his information.

[[https://raw.githubusercontent.com/stan-business/stan/main/img/stan_connect_stan_pay/stan_connect_checkout.png|alt=Stan Connect in checkout Page]]

### Stan Connect redirect

If the User is doing a checkout, the `redirect_uri` process must redirects the User to the checkout page with all information filled (firstname, lastname, email, shipping address, etc.).

## Stan Connect configuration

The Merchant **MUST** be able to save the following information:
- Client ID field : a field for setting his Stan Connect client ID
- Client secret field : a field for setting his Stan Connect client secret
- Connection Test : a button for testing the validity of the configuration, see below.

### Connection Test

When the Merchant clicks on the button it MUST do the following request using `client_id` from the field for Client ID and using `client_secret` from the field for Client secret:
```
POST /v1/oauth
Host: api.stan-app.fr
Authorization: Basic base64(client_id:client_secret)
```

It returns:
```
HTTP/2 200
Host: api.stan-app.fr
Content-Type: application/json

{
	"client_name": "...",
	"client_secret": "...",
	"merchant": {
		"id": "ce9fd114-d722-45d8-a077-bfb8ef97a79a",
		"name": "Upper",
		"website": "https://mywebsite.fr",
		"redirect_uris": [
			"https://mywebsite.fr/stan-easy-connect-authorize"
		]
	}
}
```

If it returns HTTP Status 200, it **MUST** display a message saying that the configuration is OK. Otherwise it **MUST** display that the configuration is not OK.

[[https://raw.githubusercontent.com/stan-business/stan/main/img/stan_connect_stan_pay/stan_connect_conf.png|alt=Stan Connect conf]]

# Stan Pay integration

Stan Pay is a payment gateway, it **MUST** be installed as a payment gateway.

## API Authentication

All API authentication use Basic scheme using the API Client ID (`client_id`) and API Client Secret (`client_secret`) saved in Stan Pay configuration.

[See the documentation](https://doc.stan-app.fr/#authentication)

### LIVE mode and TEST mode

Stan Pay has two independant layers :
- TEST mode : used to test the flow of payments and orders with sandbox payments. The `client_secret` starts with "test_"
- LIVE mode : used for real payments. The `client_secret` starts with "live_". LIVE mode is only available when an Account has been validated by Stan Service (Know Your Merchants).

### Security

The Website **MUST** be in HTTPS for LIVE mode payments.

## Create a Customer

Creating a customer allows Stan Service to handle payment from non Stan User.

```
POST /v1/customers
Host: api.stan-app.fr
Authorization: Basic base64(client_id:client_secret)

{
  "name": "John DOE",
  "email": "john.doe@stan-app.fr",
  "address": {
    "firstname": "John",
    "lastname": "DOE",
    "street_address": "10 rue des pins",
    "street_address_line2": "Apt 2",
    "locality": "PARIS",
    "zip_code": "75008",
    "country": "France",
    "region": ""
  },
  "phone_number": "+3357898574"
}
```

It returns:
```
{
  "id": "970fa418-3c3c-4aad-beca-f710871e20b4",
  "name": "John DOE",
  "address": {
      "firstname": "John",
      "lastname": "DOE",
      "street_address": "10 rue des pins",
      "locality": "PARIS",
      "zip_code": "75008",
      "country": "France",
      "alias": null,
      "street_address_line2": "Apt 2",
      "region": ""
  },
  "email": "john.doe@stan-app.fr",
  "phone_number": "+3357898574"
}
```

## Create a Payment

When the User selects Stan Pay as his payment method, the Website **MUST** create a payment as the following

```
POST /v1/payments
Host: api.stan-app.fr
Authorization: Basic base64(client_id:client_secret)

{
	"amount": 120,
	"order_id": "abc",
	"return_url": "https://mywebsite.fr/order/abc",
	"subtotal_amount": 100,
	"shipping_amount": 0,
	"tax_amount": 20,
	"discount_amount": 0,
	"customer_id": "970fa418-3c3c-4aad-beca-f710871e20b4",
	"state": "abcdef12345"
}
```

It returns:
```
HTTP/2 200
Host: api.stan-app.fr
Content-Type: application/json

{
	"payment_id": "5179aa1b-5d6f-4b4f-944d-5cdc166084bd",
	"state": "abcdef12345",
	"redirect_uri": "https://pay.stan-app.fr?payment_id=5179aa1b-5d6f-4b4f-944d-5cdc166084bd&state=abcdef12345"
}
```

[See the documentation](https://doc.stan-app.fr/#create-a-payment-invoice)

The User **MUST** be redirected to the returned `redirect_uri`
The Order **MUST** have the status `created` (not yet paid)

At this point Stan Service handles the whole UI flow. It will notify the Website about the payment status and redirect the User to the provided `return_url`.

## Payment status and Order status flow

Note that all architectures have their own order status labels. The following relate to commonly named order status but does not reflect exactly statuses from a specific architecture. Take it as a reference. If any doubt please refer to the Contact section.

- payment_prepared : the User selected Stan Pay payment method, there is still no payment attempt. The Order **MUST** have the status `created`. The `payment_id` **MUST** be set in the Order as a meta information.
	- payment_pending : the User has done the payment with his bank account. The payment has been accepted and will be processed by the bank in day + 1 working days. The Order **MUST** have the status `awaiting_payment`
		- payment_success : the User has done the payment with his bank account. The payment has been processed by the bank. The Order **MUST** have the status `payment_accepted`
	- payment_failure : the User didn't validate his payment with his bank account. The Order **MUST** have the status `payment_failed`
	- payment_cancelled : the User cancelled his payment. The Order **MUST** have the status `payment_cancelled`
	- payment_expired : the User abandonned the payment making it stale.  The Order **MUST** have the status `payment_cancelled`

The hierarchical representation of the payment status relate to the flow of the statuses. Every statuses follow the initial status `payment_prepared`

Note : `payment_success` follows `payment_pending` most of the time. But sometimes payments are instant, meaning that a payment **CAN** follow this flow `payment_prepared` -> `payment_success`

[See the documentation](https://doc.stan-app.fr/#the-paymentstatus-type)

## Webhook URL (or Notify URL)

Bank payments are asynchronous, a webhook URL (or Notify URL) is **MANDATORY** to notify the Website about a payment status change.

To set the Webhook URL do as the following:
```
PUT /v1/apis
Host: api.stan-app.fr
Authorization: Basic base64(client_id:client_secret)

{
	"payment_webhook_url": "https://mywebsite.fr/orders/notify"
}
```

It returns:
```
HTTP/2 200
Host: api.stan-app.fr
```

Stan Service will notify this URL whenever a payment status change by adding URI queries `?payment_id=5179aa1b-5d6f-4b4f-944d-5cdc166084bd&order_id=abc`

The notification does not provide directly the new payment status for security reasons. The Website **MUST** fetch the payment to know the status. The Webhook URL **MUST** handle the notification as the following:
```
GET /v1/payments/5179aa1b-5d6f-4b4f-944d-5cdc166084bd
Host: api.stan-app.fr
Authorization: Basic base64(client_id:client_secret)
```

It returns:
```
HTTP/2 200
Host: api.stan-app.fr
Content-Type: application/json

{
  "id": "5179aa1b-5d6f-4b4f-944d-5cdc166084bd",
  "order_id": "abc",
  "amount": 120,
  "payment_status": "payment_success",
  "merchant_id": "a585ef1f-659f-4419-bb66-51b974557af3",
  "customer_id": "970fa418-3c3c-4aad-beca-f710871e20b4",
  "is_refundable": true,
  "refunded_amount": 0,
  "created_at": "2023-03-14T10:17:24.130227+01:00"
}
```

Use this data to update the Order accordingly (refer to "Payment status and Order status flow" section).

[See the documentation](https://doc.stan-app.fr/#payment-webhook)

## Stan Pay UI

Stan Pay **MUST** be displayed as a payment method.
Stan Pay **MUST** be the default payment method when the user-agent "StanApp" is present.
Stan Pay text **MUST** be "Payer avec Stan" and the description text **MUST** be "Achat rapide et sécurisé par virement Stan"
The User **MUST** be able to select "Payer avec Stan" in the payment page.
Stan Pay icon **SHOULD** be displayed, [here is the SVG source](https://uploads-ssl.webflow.com/6244c80f2415f9499e3eb441/643e5e99547b8c7fc1cf965a_stan_pay_bg_white.svg)
Stan Pay **MUST** be automatically selected if Stan User Agent is present.

## Stan Pay Configuration

The Merchant **MUST** be able to save the following information:
- TEST mode or LIVE : a checkbox to select wheither the Website uses Stan Pay in TEST or in LIVE
- API LIVE Client ID field : a field for setting his Stan Pay API LIVE client ID
- API TEST Client ID field : a field for setting his Stan Pay API TEST client ID
- API LIVE Client secret field : a field for setting his Stan API LIVE client secret
- API TEST Client secret field : a field for setting his Stan API TEST client secret
- Connection Test : a button for testing the validity of the configuration, see below.

### Connection Test

When the Merchant clicks on the button it MUST do the following request using `client_id` from the field for API LIVE Client ID and using `client_secret` from the field for API LIVE Client secret:
```
GET /v1/payments
Host: api.stan-app.fr
Authorization: Basic base64(client_id:client_secret)
```

It returns:
```
HTTP/2 200
Host: api.stan-app.fr
Content-Type: application/json

[]
```

If it returns HTTP Status 200, it **MUST** display a message saying that the configuration is OK. Otherwise it **MUST** display that the configuration is not OK.

### Saving Configurations

When saving the configurations, the Website **MUST** set the Stan Connect redirect URI and the Webhook URL as the following:

```
PUT /v1/payments
Host: api.stan-app.fr
Authorization: Basic base64(client_id:client_secret)

{
	"payment_webhook_url": "https://mywebsite.fr/orders/notify",
	"oauth_redirect_url": "https://mywebsite.fr/stan-easy-connect-authorize"
}
```

It returns:
```
HTTP/2 200
Host: api.stan-app.fr
```

Note : it **MUST** use the LIVE Client API for this request.

# Project Structure

Stan Pay and Stan Connect **CAN** be either two separate projects and one unique projects. As reference see [Stan Pay Presta](https://github.com/stan-business/prestashop-stan-pay) [Stan Connect Presta](https://github.com/stan-business/prestashop-stan-connect) (two projects) and [Stan Sylius](https://github.com/stan-business/BrightwebSyliusStanPlugin) (one unique project).

The choice will depend on how the Website architecture is done, it **MUST** be driven by maintenability motivations and **SHOULD NOT** impact the easiness of extensions installation for Merchant.

# Stan Promo

A promo code **SHOULD** exist and **MUST** be called `stanner`, insensitive case.
The promo code `stanner` **MAY** be applied after performing a Stan Connect (in `redirect_uri` process) if it exists and if it is not already applied.
The promo code `stanner` **MAY** be applied before creating a payment with Stan if Stan User Agent is present, if the promo code `stanner` exists and if it is not already applied.

# References

Stan Sylius implementation : https://github.com/stan-business/BrightwebSyliusStanPlugin

Stan Wordpress / Woocommerce implementation : 
- Stan Connect : https://wordpress.org/plugins/stan-easy-connect/
- Stan Pay : https://wordpress.org/plugins/wc-stan-payment-gateway/

Stan Prestashop implementation :
- Stan Connect : https://github.com/stan-business/prestashop-stan-connect
- Stan Pay : https://github.com/stan-business/prestashop-stan-pay

Stan documentation : https://doc.stan-app.fr

Stan PHP client : https://github.com/stan-business/stan-php

# Contact

If you have any question please reach jonathan@brightweb.cloud
