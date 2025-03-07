Welcome to the BTCPayServer Chia Plugin wiki!

# Requirements

* A BTCPay server instance running version 2.0 or newer
* A fresh Chia wallet, created using the [Chia reference wallet](chia.net) or [Sage](sagewallet.net)

# Setup

* Install the "Chia" plugin using the "Plugins" page of your BTCPay server and restart the server.
* Get the master public key of your Chia wallet
  * **Chia reference wallet:** Follow https://docs.chia.net/troubleshooting/locating-keys/ to get the public key
  * **Sage:** Logout of your wallet, click the (...) on your wallet, then Details to get the public key
* Click "XCH on Chia" in the sidebar of BTCPay server
  * Add your master public key to enable the payment method
  * It should show a list of 100 addresses, derived from your wallet, and their balance

Now you are ready to accept XCH in BTCPay Server!
