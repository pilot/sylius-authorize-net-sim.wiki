# Payment configuration

## Authorize.Net SIM

### configuration

Due to the the `composer install` you'll prompt with the input the basic credentials to have ability use the Authorize.Net SIM payment gateway:

- **authorize.apiLoginId:** EDITME
- **authorize.transactionKey:** EDITME

In any moment it can be updated in the `parameters.yml` file

**note** don't forget to define bundle in the `App/appKernel.php` - `new S40\Bundle\PayumBundle\S40PayumBundle(),`

### important!

Authorize.Net SIM compare to others payment gates required a real public available (meant reachable from the internet) `relay url` in other words the back to the site url, to configure it follow below steps:

- login in your authorize.net account, for test is [https://sandbox.authorize.net](https://sandbox.authorize.net)
- going to the `ACCOUNT` -> `Response/Receipt URLs`
![Account](https://cloud.githubusercontent.com/assets/28564/6072940/6340f9f0-adb0-11e4-8fea-5082c19c0787.png)

## PaymentSense

### configuration

and for PaymentSense:

- **payment_sense.merchantId:** EDITME
- **payment_sense.password:** EDITME
- **payment_sense.preSharedKey:** EDITME