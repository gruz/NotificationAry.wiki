> It's mostly a note for myself, as I do this from time to time, but forget what and where to do.

# Add categories support to GJFields

In file `/libraries/gjfields/categoryext.php` in line about 80 we have a switch

```
switch ($extension)
{
	case 'com_k2':
...
```

Add you categories support here. There are several examples. I usually search in the component code where the component builds a category try. E.g. for PhocaGallery it was `/components/com_phocagallery/views/phocagallerylinkcats/view.html.php` line about 40.

Next GJFields stable release is a must.

> Note! I thought of moving the `switch` to plugin events, so I could add the categories support via an, e.g. NotificationAry event. But I refused this idea, because the `categoryext` field can be used in several my plugins. So I would need to add appropriate categories as per my plugin. So it's the proper place.