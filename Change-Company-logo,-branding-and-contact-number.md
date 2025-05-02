## What is it used for
* Logo & icon used in the Mobile Distress app as well as the Web app.
* The default company contact number is used when an End User makes a distress call when unauthenticated/in "Guest" mode

## Default company information
- Name: Lead Change Respect
- Link to website: [leadchangerespect.com.au](https://leadchangerespect.com.au/)
- Any constraints/things to note: 
  - **Logo & Icon:**
    - File name of the new logos / icon must be exactly the same. If not, then then logo won't be displayed and it will require a code change
  - **Branding:** 
    - Requires code change
  - **Default company contact number**
    - Requires code change and must be updated before building app
  - **Default company email address**
    - Refer to [Setup Email Provider](./Setup-Email-Provider)

## Steps to change logo or icon
1. Refer to [Company Logo Setup Guide](./../blob/main/docs/setup/company-logo-setup.md)

## Steps to change branding
1. Refer to [Emergency Duress App - Expo Frontend](./../blob/main/apps/expo/README.md#environment-configuration) > Environment Configuration

## Steps to change default company contact number
1. Refer to [Emergency Duress App - Expo Frontend](./../blob/main/apps/expo/README.md#environment-configuration) > Environment Configuration
   * EXPO_PUBLIC_EMERGENCY_PHONE_NUMBER

## Steps to change default company email address
1. Refer to [Setup Email Provider](./Setup-Email-Provider)
