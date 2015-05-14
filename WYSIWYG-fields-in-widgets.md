Based on [research by Mario Behrendt](http://behrendtio.github.io/2013/04/12/using-a-wysiwyg-editor-in-a-magento-widget/), formelements adds a working WYSIWYG field type to the widget instance page.  Create your field like this:

```
<field_name translate="label">
    <visible>1</visible>
    <label>Field Name</label>

    <!-- this is the important bit -->
    <type>formelements/adminhtml_renderer_fieldset_element_editor</type>
</field_name>
```
