---
url: https://developers.cloudflare.com/images/optimization/hosted-images/create-variants/
title: Create predefined variants \u00b7 Cloudflare Images docs
method: scrapling+scrapegraph
fetched_at: 2026-12-08T12:57:45.557569+00:00
---

# Create predefined variants · Cloudflare Images docs

> Source: https://developers.cloudflare.com/images/optimization/hosted-images/create-variants/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Cloudflare Images](https://developers.cloudflare.com/images/)
  3. /…

Optimization

  4. /Hosted images
  5. /Create predefined variants



# Create predefined variants

Last updated Dec 8, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewCreate a variant via the Cloudflare CLI (cf)Resize via the APIFit optionsMetadata optionsPublic access

Variants let you specify how images should be resized for different use cases. By default, images are served with a `public` variant, but you can create up to 100 variants to fit your needs. Follow these steps to create a variant.

Note

Cloudflare Images can deliver SVG files but will not resize them because it is an inherently scalable format. Resize via the Cloudflare dashboard.

  1. In the Cloudflare dashboard, go to the **Hosted Images** page.

[ Go to **Hosted images** ↗ ](https://dash.cloudflare.com/?to=/:account/images/hosted)
  2. Select the **Delivery** tab.

  3. Select **Create variant**.

  4. Name your variant and select **Create**.

  5. Define variables for your new variant, such as resizing options, type of fit, and specific metadata options.




## Create a variant via the Cloudflare CLI (`cf`)

Run `cf images variants create` with the variant ID and sizing options. This example creates a variant named `thumbnail`:
    
    
    cf images variants create \
    	--id thumbnail \
    	--options-fit scale-down \
    	--options-metadata none \
    	--options-width 1366 \
    	--options-height 768 \
    	--never-require-signed-urls

## Resize via the API

Make a `POST` request to [create a variant](https://developers.cloudflare.com/api/resources/images/subresources/v1/subresources/variants/methods/create/).
    
    
    curl "https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/variants" \
    --header "Authorization: Bearer <API_TOKEN>" \
    --header "Content-Type: application/json" \
    --data '{"id":"<NAME_OF_THE_VARIANT>","options":{"fit":"scale-down","metadata":"none","width":1366,"height":768},"neverRequireSignedURLs":true}

## Fit options

The `Fit` property describes how the width and height dimensions should be interpreted. The chart below describes each of the options.

Fit Options | Behavior  
---|---  
Scale down | The image is shrunk in size to fully fit within the given width or height, but will not be enlarged.  
Contain | The image is resized (shrunk or enlarged) to be as large as possible within the given width or height while preserving the aspect ratio.  
Cover | The image is resized to exactly fill the entire area specified by width and height and will be cropped if necessary.  
Crop | The image is shrunk and cropped to fit within the area specified by the width and height. The image will not be enlarged. For images smaller than the given dimensions, it is the same as `scale-down`. For images larger than the given dimensions, it is the same as `cover`.  
Pad | The image is resized (shrunk or enlarged) to be as large as possible within the given width or height while preserving the aspect ratio. The extra area is filled with a background color (white by default).  
  
## Metadata options

Variants allow you to choose what to do with your image’s metadata information. From the **Metadata** dropdown, choose:

  * Strip all metadata
  * Strip all metadata except copyright
  * Keep all metadata



## Public access

When the **Always allow public access** option is selected, particular variants will always be publicly accessible, even when images are made private through the use of [signed URLs](https://developers.cloudflare.com/images/optimization/hosted-images/serve-private-images/).

[PreviousServe uploaded images](https://developers.cloudflare.com/images/optimization/hosted-images/serve-uploaded-images/)[NextEnable flexible variants](https://developers.cloudflare.com/images/optimization/hosted-images/enable-flexible-variants/)

Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/images/optimization/hosted-images/create-variants.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
