## What to setup before deploying the app
Refer to following pages for more information:
1. [Readme > Getting started](./../blob/main/README.md#getting-started)
1. Create environment including database (e.g. in Azure / AWS) as per [Project README](./../blob/main/docs/README.md) documentation, incl.
   * [App architecture](./../blob/main/docs/architecture/app-architecture.md)
   * [Database architecture](./../blob/main/docs/architecture/database-design.md) 
1. [CI/CD Documentation](./../blob/main/docs/ci-cd/README.md)
1. [Install OpenTelemetry SDK](./Install-OpenTelemetry-SDK) for real-time monitoring

## Changing default settings / providers
**Note:** Below pages are quick reference guides on how to change the default out-of-the-box settings and personalise it based on your organisation's needs 

1. [Setup Identity Provider](./Setup-Identity-Provider) and Biometrics/2FA
1. [Setup Email Provider](./Setup-Email-Provider) and change default Duress email
1. [Setup Push notification Provider](./Setup-Push-notification-Provider) and change default push notification content
1. [Setup Map Provider](./Setup-Map-Provider)
1. [Setup Email Provider](./Setup-Email-Provider) and change default Duress email
1. [Setup Push notification Provider](./Setup-Push-notification-Provider) and change default push notification content
1. [Change Company logo, branding and contact number](./Change-Company-logo,-branding-and-contact-number)
1. [Setup multiple languages](./Setup-multiple-languages)
1. [Change default text](./Change-default-text)
1. [Change default html pages or URLs](./Change-default-html-pages-or-URLs)

## Build & deploy the app
Refer to:
1. **CI/CD** - [README](./../blob/main/docs/ci-cd/README.md)
1. **App - Expo Frontend** - [README](./../blob/main/apps/expo/README.md)
1. **App - .NET API** - [README](./../blob/main/apps/Api/README.md)


## What to setup post deployment
1. [Manage users](./Manage-users)
1. [Configure locations](./Configure-locations) and specifically update the default location's name, add a phone number & email address
