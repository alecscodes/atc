# AI ATC Dashboard

## What you need

There is no public version of this app. To run it, you need [Node.js](https://nodejs.org) and a [Firebase](https://firebase.google.com) project of your own, with Authentication (email and password) and Firestore, because the accounts and all data are stored there.

1. Copy `.env.example` to `.env`, and fill in the values of your web app from the Firebase console, under **Project settings**.
2. Run `npm ci`, and then `npm run dev`.

`npm run generate` makes the files for a web host of your choice, in `.output/public`.

## License

Anyone may use, change and share this project free of charge, at home or at work. **Nobody may sell it** or charge money for it, including paid hosting or support: [MIT License with the Commons Clause](LICENSE).

## Disclaimer

AI ATC Dashboard is provided **"as is"**, without warranty of any kind. You use it at your own risk, and the authors are not liable for any loss or damage, to the maximum extent permitted by law. **Never use it for real aviation.** By installing or running it, you confirm that you have read and accept the [disclaimer](DISCLAIMER.md) and the license, and that you have checked the code yourself. If you do not agree, do not use it.
