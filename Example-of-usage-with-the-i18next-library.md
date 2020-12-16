## Installation

OTA client and i18next can be installed by using **npm** or **yarn**:

```bash
npm install @crowdin/ota-client i18next
# or
yarn add @crowdin/ota-client i18next
```

## Initialization

To properly initialize i18next you need to load needed information from Crowdin distribution beforehand.  
Here is one of the possible ways of how to do it:

```typescript
import otaClient from '@crowdin/ota-client';
import i18next from 'i18next';

const client = new otaClient('{distribution_hash}');

async function init() {
    //load needed information from Crowdin distribution
    const languages = await client.listLanguages();
    const translations = await client.getStrings();
    const resources = {};
    for (const lngCode in translations) {
        resources[lngCode] = {
            translation: translations[lngCode]
        };
    }
    //initialize i18next
    await i18next.init({
        lng: languages[0],
        supportedLngs: languages,
        resources
    });
    //i18next now can be used to translate your application
    console.log(i18next.store.data);
    document.getElementById('output').innerHTML = i18next.t('key');
}

init();
```


