This document provides a set of requirements and recommendations for CMPs to use when integrating with Adobe Experience Platform (AEP) Web SDK and through Adobe Experience Platform Launch.

An example consent XDM is here: https://github.com/adobe/xdm/blob/master/components/datatypes/consent-preferences.example.1.json. Notice that there is a "consents" key at the top level. This key is NOT included in the options for the setConsent AEP Web SDK command.

The Adobe Experience Platform Web SDK will handle consent enforcement via its setConsent command. The setConsent command should be called on every page load when the consent is loaded or updated.

# CMP Requirements for use with AEP Web SDK
* The CMP should allow customers to be notified when consent is loaded or updated.
* When the consent is loaded or updated, customers should be able to map the consent preferences into XDM. 

## Customer Bridge Code Example

    var identityMap = { ... };
    CMP.whenConsentIsLoadedOrUpdated(function(categoriesString, collectedAt) {
      var categories = categoriesString.split(",");
      var consentsXdm = {
        collect: {
          val: categories.indexOf("abc") !== -1 ? "y" : "n"
        },
        personalize: {
          content: {
            val: categories.indexOf("def") !== -1 ? "y" : "n"
          }
        },
        share: {
          val: categories.indexOf("ghi") !== -1 ? "y" : "n"
        },
        metadata: {
          time: collectedAt
        }
      };
      window.alloy("setConsent", {
        consent: [{
          standard: "Adobe",
          version: "2.0",
          value: consentsXdm
        }],
        identityMap: identityMap
      });
    });

# Platform Launch Integration without CMP Extension Support
For a customer to integrate with Platform Launch without a CMP Extension, they will need to create a rule with a custom code event and an AEP Web SDK Set Consent action:
![](https://github.com/jonsnyder/images/blob/main/Custom%20Code%20Rule.png?raw=true)
