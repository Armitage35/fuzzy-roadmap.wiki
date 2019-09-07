# Privacy

> This document aims at providing a better understanding on how Fuzzy-roadmap uses collected data in order to improve its services.

## General attitude

This application has been built by [Adrien D. Ahlqvist](http://armitageweb.net) and its objective is primarily to help other product owners build easy to read roamdaps. The author is trying his best to make this application as private as possible.

Note that the author is in no way a lawyer and is doing his best to cover as much as possible but if anything is missing, feel free to get in touch with me.

The data protection officer is [Adrien D. Ahlqvist](http://armitageweb.net) and can be contacted at any point for any inquiery or request to delete data.

## Privacy by design

Fuzzy-roadmap is a client-side application that uses neither a server or a database. As such, the only information that is transmistted about your use is for tracking purpuses.

We do not enable tracking by default: to enable tracking, you need to activate it in your settings. If this box is not checked, the tracking scripts are not even loaded in your machine.

We do not sell or give information to anyone.

### User identification

The user you does not need to provide personal informations about him/herself in any ways to make the app work. Those details can be provided by only serve cosmetic purpuses and are used as unique indentifier for tracking.

### Tracking

Fuzzy-roadmap uses Segment to load tracking scripts and to track events as well as to identify users. Fuzzy roadmap uses the following services for tracking:

- Mixpanel: collects event information as well as user details
  - Data retention: 5 years (this is unwanted but this tool does not provides the means to reduce this duraton)
- Google analytics: collects page load but does not get sent user information
  - Data retention: collected data is kept for 12 month
- Rollbar: collects client-side error. This lets us know when something gets broken. Does not access user details information.

## Hosting

This application is hosted on GitHub and runs on GitHub pages.
