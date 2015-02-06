# Payment configuration

## Authorize.Net SIM

### configuration

Due to the `composer install` you'll be prompted to input basic credentials to be able to use the Authorize.Net SIM payment gateway:

- **authorize.apiLoginId:** EDITME
- **authorize.transactionKey:** EDITME

They can be updated anytime in the `parameters.yml` file

**note** don't forget to define the bundle in the `App/appKernel.php` - `new S40\Bundle\PayumBundle\S40PayumBundle(),`

### important!

Authorize.Net SIM, unlike other payment gates, requires a real publicly available (i.e. reachable from the Internet) `relay url`, in other words a way back to the site url. Please follow the steps below to configure it:

- login in your authorize.net account, for test is [https://sandbox.authorize.net](https://sandbox.authorize.net)
- go to `ACCOUNT` -> `Response/Receipt URLs`
![Account](https://cloud.githubusercontent.com/assets/28564/6072940/6340f9f0-adb0-11e4-8fea-5082c19c0787.png)
- add relay back url `http://your-domain.com/payment/notify/unsafe/authorize_net_sim`
![relay url](https://cloud.githubusercontent.com/assets/28564/6072965/a84e336e-adb0-11e4-8b1f-de6f09f8fc9e.png)

## testing

Unfortunately Authorize.Net SIM is not user friendly for testing what happens in the system. In case an error occurs, most of the time you get a message like:

![error](https://cloud.githubusercontent.com/assets/28564/6073024/7dcb7286-adb1-11e4-890c-1af8ec4c0d9f.png)

which will say that your transaction is OK or KO, and nothing more to help you understand what you need to check. But almost all problems you'll encounter are tied to the `relay url` and there is a way to test it to make sure that our back url gets a correct response. 

To test a relay url like `http://your-domain.com/payment/notify/unsafe/authorize_net_sim` you need any client which can send POST request to the specified url like curl, httpie, or awesome Postman google chrome plugin. 

The below image explains the basic parameters list which is contained in the response from Authorize.Net and answer on what our server should return.
![testing](https://cloud.githubusercontent.com/assets/28564/6073142/0dbe9df4-adb3-11e4-9f4a-1d6534440525.png)

If you get any error, this will cause errors on the Authorize.Net side response.

## PaymentSense

### configuration

and for PaymentSense:

- **payment_sense.merchantId:** EDITME
- **payment_sense.password:** EDITME
- **payment_sense.preSharedKey:** EDITME

PaymentSense is ready to use from the box, no additional action needed, just fill in the correct credentials data. 

**note** It looks like the merchant password is valid 2 weeks after adding it in the Administration panel, at least for the `test` account. Before you start testing, I highly recommend you to create a new password for the test merchantId, or else there will be a hight probability to get the following error:

![error](https://cloud.githubusercontent.com/assets/28564/6073243/4da59ca0-adb4-11e4-8022-6ffd81eba4c6.png)