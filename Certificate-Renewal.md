### Compatibility 

* :white_check_mark: 2.1 | :white_check_mark: 2.0 | :white_check_mark: 1.9 | [...](Roadmap)

### Background

1. Renewals only.  For new orders, see [generate certificate](generate-certificate) steps instead.
1. Any remaining days on your previous certificate will roll into the renewed certificate.
1. Renewal discounts are applied automatically.  Contact support@qz.io with any questions.
1. Multi-year discounts are applied automatically.  Contact support@qz.io with any questions.

### Steps

#### Renew License

1. Navigate to https://buy.qz.io/myaccount.asp (alternatively, https://buy.qz.io and click "My Account" at the top of the screen)

1. Once signed in click "Buy Now" at the top of the screen.

1. Select **ADD TO CART** on the appropriate product (Premium Support or Company Branded + Premium Support)

   > <img src="https://user-images.githubusercontent.com/6345473/98277352-44b80280-1f65-11eb-9d43-181e513394f6.png" width="700px"/>

1. Enter in the desired years you wish to purchase and select **PROCEED TO CHECKOUT**.

   > <img src="https://user-images.githubusercontent.com/6345473/98277656-995b7d80-1f65-11eb-9d9c-1450f587b698.png" width="700px"/><br>
   > **Note:**  Price should be discounted for renewals, reach out to support@qz.io if a discount does not display.

1. **IMPORTANT**: Towards to bottom of the page, there will be a section to add in your current product key.  After putting in your product key, along with all of the other required information, select **CHECKOUT**

   > <img src="https://user-images.githubusercontent.com/6345473/98278136-2e5e7680-1f66-11eb-9340-37e18586c4f9.png" width="700px"/>

1. You will be emailed and assigned a new product key.  Any remaining days on your previous certificate will roll into the renewal.

#### Renew Certificate

1. Log in here https://qz.io/login/ using your email and newly assigned product key

   <img src="https://user-images.githubusercontent.com/6345473/98278673-ee4bc380-1f66-11eb-87c4-6e8e4225480a.png" width="500px"/>

1. Select QZ Tray
 
   ![image](https://cloud.githubusercontent.com/assets/12505463/22176739/b2535e5e-dfde-11e6-8759-b38c671e8c55.png)

1.  If you do not need to change any of the information on the certificate from the previous year (e.g. Company Name), it is recommended to click the "Renew certificate" button at the top of the page. This is the easiest option, as only 1 file (digital-certificate.txt) needs to be replaced on the server.

      ![image](https://user-images.githubusercontent.com/12505463/53462309-64b5c580-3a11-11e9-8ebe-e733c5baa421.png)

1. Alternately, if you need to change the information and **still have the `public-key.txt`**, follow these steps:
    #### Change Certificate Information Using Public Key
    <details>
    <summary>Click <ins>here</ins> to expand steps</summary>

    * **These steps should ONLY be required if you wish to change information on the certificate.**
    * Click "Please generate the CSR for me"
    * Click "I already have a public/private key pair that I want to use for signing."
    * Copy and paste the contents of the `public-key.txt` into the box.
        * **⚠️ WARNING:** Do **NOT** paste your `private-key.pem`, it will result in a bad certificate!
    * Fill out the required information, then hit **Submit request**
        ![image](https://cloud.githubusercontent.com/assets/12505463/22178472/21705096-e005-11e6-862b-425e731a68ad.png)
    * After a few seconds a new field will appear at the bottom of the page.  Download the public key, private key, and certificate
        * **Note:** PKCS#12 format is required for .NET, while PEM format is required by most other environments
        ![image](https://user-images.githubusercontent.com/12505463/39555640-cec7468e-4e48-11e8-867b-c1daf2febede.png)

    </details>

1. Alternately, if you need to change the information and **do NOT have the `public-key.txt`**, follow these steps:

    #### Change Certificate Information Without Public Key
    <details>
    <summary>Click <ins>here</ins> to expand steps</summary>

    * **These steps should ONLY be required if the `public-key.txt` is lost AND you wish to change information on the certificate.**
    * Click "Please generate the CSR for me."
    * Click "I don't have a key pair yet. Please generate one for me."
        ![image](https://cloud.githubusercontent.com/assets/12505463/22178497/f17ba772-e005-11e6-9212-151250ed9e5f.png)
    * Fill out the required information, then hit **Submit request**
        ![image](https://cloud.githubusercontent.com/assets/12505463/22178472/21705096-e005-11e6-862b-425e731a68ad.png)
    * After a few seconds a new field will appear at the bottom of the page.  Download the public key, private key, and certificate
        * **Note:** PKCS#12 format is required for .NET, while PEM format is required by most other environments
        ![image](https://user-images.githubusercontent.com/12505463/39555640-cec7468e-4e48-11e8-867b-c1daf2febede.png)

    </details>

### Replacing Certificate

* Use the `digital-certificate.txt` on your website in place of the old copy(s)

    * The certificate is generally located in a public directory accessible by JavaScript `$.ajax()` or `fetch()`.
    * Find and replace `digital-certificate.txt` on your web server.
       * If the contents of this file were instead pasted directly into code, search project for `-----BEGIN CERTIFICATE-----`.
    * Since QZ Tray 2.0.8, [simply replacing `digital-certificate.txt` is all that is needed](https://github.com/qzind/tray/commit/b048ff49e3bfe655688dd064bf7e0fbff0cdc73c).

    #### Replacing Certificate (Deprecated)
    Websites that were integrated prior to QZ Tray 2.0.8 may need to manually clear the cache. 

    <details><summary>Click <ins>here</ins> to expand steps</summary>

   * **⚠️ WARNING:** The `?modify_url` technique is available for historical purposes and discouraged.  Instead, please use a [`cache` flag](https://github.com/qzind/tray/commit/b048ff49e3bfe655688dd064bf7e0fbff0cdc73c) for `$.ajax()`, `fetch()`, etc.
   * You can force a reload of the cache by modifying the URL. e.g.
      ```diff
      - http://foo/bar/digital-certificate.txt
      + http://foo/bar/digital-certificate.txt?modify_url
      ```

   * If the above URL is referenced from a JavaScript file, the script file may need to be force refreshed as well, e.g:

      ```diff
      - <script src="foo/bar/myscript.js"></script>
      + <script src="foo/bar/myscript.js?modify_url"></script>
      ```

    </details>

### Replacing Private Key
Most renewals will re-use the old `private-key.pem` or `private-key.pfx`.  These steps are provided ONLY in the event that the `private-key.pem` or `private-key.pfx` was replaced as part of the renewal process.  Do NOT perform these steps unless you explicitly generated a new private key above.
<details><summary>Click <ins>here</ins> to expand steps</summary>

   * If a new `private-key.pem` or `private-key.pfx` was generated above replace this as well.  This varies per-platform.  Please contact a developer and place support@qz.io on copy of communications.
   * The private key is generally located in a non-public directory, used by a [signing mechanism](https://qz.io/wiki/signing-messages).  This is generally referenced in a file named `sign-message.php` or [similar](https://github.com/qzind/tray/tree/master/assets/signing).
   * If the contents of the private key were instead pasted directly into code, search project for `-----BEGIN PRIVATE KEY-----`.
    </details>


### Public Key
   * The `public-key.txt` does not need to be replaced as it is not needed for signing or licensing.  Hang onto this file for [edge-case reissuance](#change-certificate-information-using-public-key).

Questions, comments or concerns, please contact support@qz.io.