# iPay integration example

One PHP file that takes a payment through iPay's hosted page, from the order form to checking the result. I wrote it while working at iPay, as an example to share with outside developers.

It matches the gateway as of July 2020 (version 3). Check iPay's current documentation before building on it.

## How it works

1. The form collects the amount, currency, phone number and email.
2. The script joins the fields **in a fixed order** and signs them with your secret key (HMAC SHA-1).
3. The customer pays on iPay's page.
4. iPay sends the customer back, and the script asks iPay what really happened.

Step 2 is the one to get right: with one field missing or out of order, the signature no longer matches.

## What the result codes mean

| Code | Meaning |
|---|---|
| `aei7p7yrx4ae34` | Paid |
| `fe2707etr5s4wq` | Failed |
| `bdi6p2yy76etrs` | Pending |
| `dtfi4p7yty45wq` | Paid less than the order |
| `eq3i7p5yt7645e` | Paid more than the order |
| `cr5i3pgy9867e1` | This code was already used |

## Run it

```bash
php -S localhost:8000
```

Open http://localhost:8000. Set `$vendorId`, `$hashKey` and the `cbk` address in `index.php` to your own. `indextg.php` is the same flow for Togo.

## Before you use it for real

This is a teaching script. It prints the signature and every field so you can see them. In production, keep the key out of the code, don't print any of that, and escape everything that came from the user.
