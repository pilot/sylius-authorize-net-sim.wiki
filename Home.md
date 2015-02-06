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
- add relay back url `http://your-domain.com/payment/notify/unsafe/authorize_net_sim`
![relay url](https://cloud.githubusercontent.com/assets/28564/6072965/a84e336e-adb0-11e4-8b1f-de6f09f8fc9e.png)

## testing

Unfortunately Authorize.Net SIM is not a user friendly to test what are happen in the system, most time on all error which may occur you get message like:

https://cloud.githubusercontent.com/assets/28564/6073024/7dcb7286-adb1-11e4-890c-1af8ec4c0d9f.png

Which may say that transaction is OK or not OK, nothing more where you can understand what need to check. But almost all problem is tie to the `relay url` and we have a way how to test it to make sure that our back url is response correct. 

To test relay url like `http://your-domain.com/payment/notify/unsafe/authorize_net_sim` you need any client which can send POST request to the specified url like curl, httpie, or awesome Postman google chrome plugin. 

The below image explain the basic parameters list which is contain in response from the Authorize.Net and answer what should return our server.
[https://cloud.githubusercontent.com/assets/28564/6073142/0dbe9df4-adb3-11e4-9f4a-1d6534440525.png](testing)

If you get any error this is lead to cause error on the Authorize.Net side with the response.

## PaymentSense

### configuration

and for PaymentSense:

- **payment_sense.merchantId:** EDITME
- **payment_sense.password:** EDITME
- **payment_sense.preSharedKey:** EDITME