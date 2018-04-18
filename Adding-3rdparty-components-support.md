> It's mostly a note for myself, as I do this from time to time, but forget what and where to do.

If a component is properly written for joomla, some or all of the steps can be avoided. E.g. if a component uses native Joomla categories, we don't need to do many things with categories special code.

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

# Add categories tree building for mailbody

# Add custom template

# Add contentItem object fields mapping

NA functions use a normalized `$contentItem` object derived from a regular Joomla article. But thirdparty components can have another content item object fields. E.g. Joomla articles uses "title" but another component may use "name". Or Joomla article uses "created" for article creation time, but a component may use "date". So when  debugging and examining an object passed by a 3rdparty extension to e.g. `onContentAfterSave` we must find out such fields and map them in `/plugins/system/notificationary/Traits/Properties.php` in `protected $object_variables_to_replace = array (`