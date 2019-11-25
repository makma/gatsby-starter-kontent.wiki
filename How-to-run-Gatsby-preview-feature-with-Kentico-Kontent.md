1. Fork [gatsby-starter-kontent](https://github.com/Kentico/gatsby-starter-kontent) repository and switch to "preview-functionality" branch.
2. Create a new project in https://app.kontent.ai/.
3. Go to [Kontent Template Manager](https://kentico.github.io/kontent-template-manager/migrate-content-items) and import our sample project `479c94ca-8760-00f5-6b07-15d19b791204` into your project. This project contains a registered Gatsby preview functionality on `Speaking engagement` content type.
4. Get projectId and preview Delviery API key of this project and us it in _gatsby-config.js_ in `deliveryClientConfig` section in format like:
```Javascript
deliveryClientConfig: {
  projectId: '<Project Id>',
  globalQueryConfig: {
    usePreviewMode: true,
  },
  previewApiKey: '<Preview Api Key>',
  typeResolvers: []
},
```
5. Go to https://www.gatsbyjs.com/dashboard/sites, create a new site,  click _I already have a Gatsby site_, _Add a new organization_ - select your organization and newly created repository, switch to `preview-functionality` branch, _Install Gatsby Cloud_, copy POST endpoint URL and save changes. _Create site_.

6. Go to Kontent to your project to _Content Types_ > _Speaking engagement_ and edit _Gatsby preview_ custom element. Use your preview API key and copied gatsby webhook URL. Save changes. 