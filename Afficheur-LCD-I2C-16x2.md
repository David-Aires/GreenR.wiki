Les LCD sont utiles pour créer des projets autonomes. Cet écran LCD utilise une interface I2C, ce qui signifie que l'utilisation de ce produit nécessite moins de broches que ne le ferait un écran LCD 16x2 standard (seulement quatre connexions, VCC, GND, SDA et SCL sont nécessaires). Et c'est rétro-éclairé. L'adresse I2C est généralement décimale 39, hex 0x27. Ces périphériques peuvent parfois être trouvés à décimal 63, 0x3F. Il est très facile de trouver une adresse I2C sur Arduino en utilisant i2c_scanner.

Nous vous suggérons d’utiliser la bibliothèque LiquidCrystal_I2C avec Arduino.

*Source: https://www.oddwires.com/16x2-lcd-display-with-i2c-interface/*