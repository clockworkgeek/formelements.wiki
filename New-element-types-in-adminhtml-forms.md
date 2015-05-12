### HTML5 Input Fields
When developing forms for admin pages the typical method looks something like this:

```
$form = new Varien_Data_Form();

$form->addField('field_name', 'text', array());
```

The second parameter, the field type, normally must be a class in `/lib/Varien/Data/Form/Element/`.  To use new types they must first be declared like this:

```
$form->addType('number', 'Clockworkgeek_Data_Form_Element_Number');
```

[A convenience class is provided](https://github.com/clockworkgeek/formelements/blob/master/lib/Clockworkgeek/Data/Form.php) with the new types already in place.  Here is an example of it's use, you can see how easy it is:

```
$form = new Clockworkgeek_Data_Form();

$form->addField('field_name', 'number', array());
```

---

### Complex Element Types
Because the 'media URL' and 'widget' types are based on WYSIWYG features they require the same Javascript to be present on form pages.  Edit the layout XML file for your module to include the `editor` handle:

```
<layout>
    <adminhtml_exampleformpage_edit>
        <update handle="editor" />

        ...other definitions go here...
    </adminhtml_exampleformpage_edit>
</layout>
```
