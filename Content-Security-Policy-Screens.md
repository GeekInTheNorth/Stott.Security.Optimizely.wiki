## Content Security Policy Settings

The CSP Settings tab is the first of three tabs dedicated to managing your Content Security Policy and contains two sections.

**Updated in version 2.3.0.0 to to consolidate CSP Settings and CSP Sandbox tabs into a single tab.**

### Content Security Policy - General Settings

This section allows you to enable or disable your content security policy as well as to put it into a reporting only mode.  If Use Report Only Mode is enabled, then any third party source that is not included in your list of CSP Sources will not be blocked, but will show up in your browser console as an error while still executing.  It is recommended that you enable the Report Only mode when you are first configuring and testing your Content Security Policy.

This AddOn has the ability to add both internal and external Content Security Policy reporting endpoints to the CSP definition.  In order for functionality like the Violation tab and External Allowlist to function, the "Use Internal Reporting Endpoints" option needs to be turned on.  If you want to send your CSP reports to an external provider, then you will need to tick "Use External Reporting Endpoints" and provide values for both "External Report-To Endpoint" and "External Report-Uri Endpoint"

Some digital agencies will be responsible for multiple websites and will have a common set of tools that they use for tracking user interactions.  The Remote Allow List properties allow you to configure a central allow list of sources and directives.  When a violation is detected, this module can check this allow list and add the extra dependencies into the CSP Sources.  You can read more about this further on in this documentation.

![CSP Settings Tab - General Settings](https://github.com/GeekInTheNorth/Stott.Security.Optimizely/blob/main/Images/CspSettingsTab-2A.png?raw=true)

| Setting | Default | Recommended |
|---------|---------|-------------|
| Enable Content Security Policy (CSP) | false | true |
| Use Report Only Mode | false | false (true during initial configuration) |
| Use Internal Reporting Endpoints | false | true |
| Use External Reporting Endpoints | false | false |
| External Report-To Endpoint | *empty* | *empty* |
| External Report-Uri Endpoint | *empty* | *empty* |
| Use Remote CSP Allow List | false | |
| Remote CSP Allow List Address | *empty* | |
| Upgrade Insecure Requests | false | false |
| Generate Nonce | false | true |
| Use Strict Dynamic | false | true |

### Content Security Policy - Sandbox Settings

The CSP Sandbox section is dedicated to the **sandbox** directive.  Unlike other directives such as **script-src**, the **sandbox** directive does not operate grant permissions to sources, but instead instruct the browser on what APIs and browser functionality the website can access.

![CSP Settings Tab - Sandbox Settings Section](https://github.com/GeekInTheNorth/Stott.Security.Optimizely/blob/main/Images/CspSettingsTab-2B.png?raw=true)

## Content Security Policy Sources

The CSP Sources tab is the second of four tabs dedicated to managing your Content Security Policy.  This tab has been designed with the premise of understanding what a third party can do and to allow you to grant a third party access to multiple directives all at once and so that you can remove the same third party source just as easily.  Each directive is given a user friendly description to allow less technical people to understand what a third party can do.

**Updated in version 2.0.0.0 to include source and directive filtering.**

![CSP Sources Tab](https://github.com/GeekInTheNorth/Stott.Security.Optimizely/blob/main/Images/CspSourcesTab.png)

Recommendations:

- Only grant **default-src** to either the **'self'** or **'none'** directive.
  - Granting **'self'** the **default-src** directive will say that the current site can perform actions on itself by default.
  - Granting **'none'** the **default-src** directive will say that neither the current site or any third party can perform any action by default.  This will require you to grant specific directives to **'self'**
- Make sure that you turn on Report Only mode when altering and testing your Content Security Policy.
- Make sure that you turn off Report Only mode when you are confident the right sources have the right directives.
- Make sure that you test all of the following to make sure they do not report errors before turning off report only mode.
  - CMS Editor Interface
  - CMS Admin Interface
  - Third Party Plugin Interface
  - Login / Logout functionality

## Content Security Policy Violations

The CSP Violations tab is the forth tab dedicated to managing your Content Security Policy.  This tab requires a developer to add the reporting view component to the website (read more below under CSP Reporting).  When the plugin receives a report of a violation of the Content Security Policy, it will make a record of the third party source and what directive was violated. This is then presented to the user so that that can see how often a violation is happening and when it last happened.  A handy **Create CSP Entry** button allows the user to quickly merge the violated source and directive into the Content Security Policy.

**Updated in version 2.0.0.0 to include source and directive filtering.**

![CSP Violations Tab](https://github.com/GeekInTheNorth/Stott.Security.Optimizely/blob/main/Images/CspViolationTab.png)