# Bonuskaart

The iOS app for Albert Heijn, a Dutch supermarket chain, doesn't support adding your bonuskaart (customer loyalty card) to your Apple Wallet.

Solutions exist for this, like [Bijdehand](https://bijdehandapp.nl), and in iOS 27 it is now also possible to create a card from within the Apple Wallet app itself. However, I wanted my bonuskaart to look like the actual [in-app card](src/screenshot.png), and not some boring-looking generic card.

So, this repo takes a screenshot of the app and, using a little bit of Bash and ImageMagick, turns it into a `.pkpass`-file ready to be installed on your iPhone.

It looks like this:

![](preview.jpg)
