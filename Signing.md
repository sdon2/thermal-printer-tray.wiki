### Compatibility
*  :white_check_mark: 2.2 | :white_check_mark: 2.1 | :white_check_mark: 2.0 | :no_entry: 1.9 | [...](Roadmap)

## Background
Removing pop-ups to achieve silent printing requires message signing for each print function. This tutorial will demonstrate the steps needed for leveraging our `digital-certificate.txt` and `private-key.pem` to sign messages.  This also applies to pop-ups for serial, usb or network communications.

## Walk Through Tutorials

We have several tutorials/videos that walk you through using the `demo` and `sample.html` webpage that ships with our software.

* Video tutorials 🎥 :
    * [C# Signing Tutorial (YouTube)](https://youtu.be/u3XcvAEWvEI)
    * [PHP Signing Tutorial (YouTube)](https://youtu.be/OalEU2mZdEw)
    * [JavaScript Signing Tutorial (YouTube)](https://youtu.be/X72y6ZZTWzE)
* Written tutorials 📜 :
   * [PHP Signing Tutorial](signing-examples#php)
   * [JavaScript Signing Tutorial](signing-examples#javascript)

## Overview
1. [Generate Signing Keys](#generate-signing-keys)
1. [Create your back-end function](#create-your-back-end-function)
1. [Create your client-side functions](#create-your-client-side-functions)
   * [Create `qz.security.setCertificatePromise`](#setcertificatepromise)
   * [Create `qz.security.setSignaturePromise`](#setsignaturepromise)
1. [Advanced Configurations](#advanced-configurations)
   * [Client Side Signing with JavaScript](signing-examples#javascript)
   * [Alternatives to `fetch();`](#alternatives-to-fetch)
   * [Demo Keys](#demo-keys)
   * [Key Requirements](#key-requirements)

## Generate Signing Keys
In order to remove the dialogue warnings, a certificate and private trusted by the root certificate in QZ Tray must be generated. "Premium Support" and "Company Branded" customers may generate a `digital-certificate.txt` and a `private-key` in `pem` and `pfx` formats [through our portal following these steps](generate-certificate)

Once you've downloaded these, copy them to your webserver.

1. Move your `private-key.pem` to your webserver. 
   * **Note:** If in a .NET environment, you will need to use the `pfx` format instead.
1. Move `digital-certificate.txt` to your server. Make this publicly available so it can be accessed through AJAX.
   * **Note:** This will need to be replaced every 1-5 years, depending how long you purchased support for

## Server-Side Signing
Utilizing a back end function / controller is the preferred method for implementing signing. If a 100% client-side solution is mandatory, please reference this tutorial for a [JavaScript signing example](#signing-examples#javascript).

### Create your back end function
Any language capable of reading an RSA private key and generating an SHA512 (or for 2.0 users, SHA1) base64 encoded signature hash will work.
We have examples in many other languages including: [Ruby, Python, JavaScript, C#, J#, Java, ASP and VB](https://github.com/qzind/tray/tree/master/assets/signing)

* Create a function/controller on your back-end server. In this example, we created `sign-message.php` with the below contents.
   * Make sure to update the `$KEY` with the correct path to your private key.

In the next steps we will call this function using AJAX.

```php
<?php
$KEY = 'path/to/private-key.pem';

$req = $_GET['request']; //GET method
$privateKey = openssl_get_privatekey(file_get_contents($KEY));

$signature = null;
openssl_sign($req, $signature, $privateKey, "sha512"); // Use "sha1" for QZ Tray 2.0 and older

if ($signature) {
   header("Content-type: text/plain");
   echo base64_encode($signature);
   exit(0);
}

echo '<h1>Error signing message</h1>';
exit(1);
?>
```

### Create your client side functions
Both of these functions are required in order to remove all of the dialogue warnings. QZ Tray will automatically call these as needed.

#### setCertificatePromise
This function is called automatically when the initial websocket connection between the browser and QZ Tray is attempted.

* Add the below code snippet to your webpage, before any qz function calls.
   * You can test if your certificate is loading properly by connecting to your webpage. If the dialogue pop-up contains your company's information, this is working correctly.

   ```js
   qz.security.setCertificatePromise(function(resolve, reject) {
      fetch("assets/signing/digital-certificate.txt", {cache: 'no-store', headers: {'Content-Type': 'text/plain'}})
         .then(function(data) { data.ok ? resolve(data.text()) : reject(data.text()); });
   });
   ```

> `fetch()` can be replaced with any ajax library of choice (`$.ajax()`, `xhr`, `PageMethods`, etc).

#### setSignaturePromise
This function is called automatically on each print/function call. It is responsible for getting a base64 signature from the back-end function created in the previous step.

* Add this function directly below your `setCertificatePromise`

   ```js
   qz.security.setSignatureAlgorithm("SHA512"); // Since 2.1
   qz.security.setSignaturePromise(function(toSign) {
      return function(resolve, reject) {
         fetch("/secure/url/for/sign-message?request=" + toSign, {cache: 'no-store', headers: {'Content-Type': 'text/plain'}})
            .then(function(data) { data.ok ? resolve(data.text()) : reject(data.text()); });
      };
   });
   ```

That's it! If everything is working, all dialogue windows should be trusted. You should be able to "Allow" and "Remember this decision".

## Advanced Configurations

### Client Side Signing with JavaScript

A pure client side/offline solution is supported. This method is not preferred as it exposes your private key and signature. Please refer to the below guide for a walk-through tutorial on this setup.

* [Client side signing with JavaScript](signing-examples#javascript)

### Alternatives to `fetch`
Our samples use `fetch();`, however you can use any AJAX method to retrieve the certificate/signature

#### $`.ajax` Method:
```js
qz.security.setSignatureAlgorithm("SHA512"); // Since 2.1
qz.security.setSignaturePromise(function(toSign) {
   return function(resolve, reject) {
      $.post("assets/signing/sign-message.php", {request: toSign}).then(resolve, reject);
   };
});
```

#### .NET `PageMethods`
.NET conveniently exposes a promise-friendly `PageMethods` object which is capable of calling a server-side .NET function by name directly from JavaScript.  This assumes a [server-side signing example](2.0-Signing-Messages#server-side-signing-method) has already been setup in C#, VB.NET, etc.

```js
qz.security.setSignatureAlgorithm("SHA512"); // Since 2.1
qz.security.setSignaturePromise(function (toSign) {
   return function (resolve, reject) {
      PageMethods.SignMessage(toSign, resolve, reject); 
   };
});
```
## Demo Keys
A demo key pair can that is trusted by QZ Tray can be generated for development. The key pair will only work with the QZ Tray installation on the computer you generate them on, but it will allow you to setup silent printing for development.


1. With QZ Tray installed on your dekstop, go to QZ Tray > Advanced > Site Manager
2. Click the `+` sign and Create New

   ![image](https://user-images.githubusercontent.com/12505463/151623427-c3367b1e-335c-481c-b2f8-f8f8d8415b20.png)

3. Click "Yes" to create the keys, "Yes" to automatically install, and "Yes" to automatically copy the keys to `override.crt`
4. Allow any UAC (on Windows) prompts for the installation to complete.
5. A `QZ Tray Demo Cert` folder will be placed on your desktop with keys the `digital-certificate.txt` and `private-key.pem` you can use for signing.

### Key Requirements
| Component                 | Format   | Description                                                  |
|---------------------------|----------|--------------------------------------------------------------|
| `private-key.pem`         | `PKCS#8` | :key: Private key used for signing, must be 2048-bit                           |
| `private-key.pfx`         | `PKCS#12` | :key: Optionally replaces `.pem` file for .NET environments, must be 2048-bit |
| `digital-certificate.txt` | `x509`   |:lock: Trusted certificate                                    |

### To override the Trusted Root certificate:
* Launch QZ Tray using manually specified certificate (since 1.9.7)

   ```bash
   java -Xms512M -DtrustedRootCert=override.crt -jar qz-tray.jar
   ```

   * For more command-line options, see [Command Line Usage](Command-Line#command-line-usage)

* Or alternately via `qz-tray.properties` (since 2.0.2)

   ```properties
   authcert.override=override.crt
   ```

* Or since 2.1, just provide a file called `override.crt` (e.g. `C:\Program Files\QZ Tray\override.crt`)
