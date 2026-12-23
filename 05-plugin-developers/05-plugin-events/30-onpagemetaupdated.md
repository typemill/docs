# onPageMetaUpdated

This event is triggered after the meta-data of a page or folder have been updated in the author interface. The event is fired after the new meta-data have been stored and the navigation has been refreshed, so you can read a consistent state. The event can be useful if you want to invalidate caches or sync additional data, e.g. when visibility flags like `hide`, `noindex`, `allowedrole` or `alloweduser` have changed.

## Availability

This event is only available for the API endpoint (post) /api/v1/meta.

## Data

The method `setData` is not available for this event.

| Getter/Setter | Type | Required | Description | 
|:---|:---|:---|:---|
| getData | mixed | - | Returns an array with the item, the complete updated metadata, the updated tab and the url of the page. | 

## Example Data

```
array(
    'item'      => (object),
    'metadata'  => (array),
    'tab'       => (string),
    'url'       => (string),
)
```

## Example Usage

```php
<?php

namespace plugins\myplugin;

use \typemill\plugin;

class myplugin extends plugin
{
    public static function getSubscribedEvents()
    {
        return [
            'onPageMetaUpdated' => 'onPageMetaUpdated'
        ];
    }

    public function onPageMetaUpdated($data)
    {
        $pageData   = $data->getData();
        $item       = $pageData['item'] ?? false;
        $metadata   = $pageData['metadata'] ?? false;
        $tab        = $pageData['tab'] ?? false;
        $url        = $pageData['url'] ?? false;

        # do something, e.g. invalidate a search index when visibility flags changed
    }
}
```

## See also

* [onMetaLoaded](/plugin-developers/plugin-events/onmetaloaded) event for plugin developers with the meta-data of a page on frontend requests.
* [onMetaDefinitionsLoaded](/plugin-developers/plugin-events/onmetadefinitionsloaded) event for plugin developers with the meta-definitions.
* [Update meta](/api/update-meta) in the API documentation for the endpoint that fires this event.
