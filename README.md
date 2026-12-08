# Groot Crypto Terminal

A paper-trading screen for BTC, ETH, SOL, XRP, DOGE, and ADA. No real money, no exchange keys, and no real orders.

Prices come from Coinbase's public market API and refresh about every 15 seconds while the app is open. The paper account is saved in the browser on that phone or computer. Closing the app pauses new trades.

## Install on iPhone

1. Open the site in Safari.
2. Tap the Share button.
3. Tap Add to Home Screen, then Add.

## On a Mac

Open the site in a browser. Use Terminal, Scorecard, History, and Settings along the bottom.

Reset account asks before it erases the saved paper balance and trade history on that device.

Aggressive mode (fake money, $100 start) can also buy BTC and ETH call and put options, with real prices from Deribit's public data (no keys). It only buys options, so the most it can lose is what it paid. The Options switch is on the terminal in Aggressive mode. If Deribit can't be reached, prices are estimated and labeled that way.

Aggressive mode (fake money) also has a Scalp switch (default ON): fast long and short trades on 1-minute Coinbase charts, held 30 minutes at most, with targets of 0.6–1.5%. It watches the top coins on Coinbase by 24-hour volume plus every meme coin with enough trading (stablecoins and wrapped coins left out) and refreshes that list every 30 minutes. It skips a trade unless the target is well above the 0.1% fee on each side plus an estimated slippage. Up to 3 scalps at once, meme coins at half size, no leverage. It only trades while the app is open and on screen.

Paper modes never trade real money. The Live tab shows the real Crypto.com account by reading an encrypted status from the separate live bot, which keeps the exchange keys on its own computer, trades spot only, and never withdraws. This page never holds exchange keys.

This is not financial advice. Most simple bots lose money.
