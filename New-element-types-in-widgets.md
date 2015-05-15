When creating widget parameters it is possible to specify new types as block aliases.  In your `widget.xml` file set the `<type>` node to one of the following:

- `formelements/adminhtml_renderer_fieldset_element_color`
- `formelements/adminhtml_renderer_fieldset_element_email`
- `formelements/adminhtml_renderer_fieldset_element_number`
- `formelements/adminhtml_renderer_fieldset_element_url`
- `formelements/adminhtml_renderer_fieldset_element_mediaurl`

The last is "mediaurl" which stores the path of a media file as text.  If you print the value on the frontend it might look like `{{media url="foobar.png"}}` which isn't helpful.  The trick here is to pass that text through a template filter such as `cms/template_filter`.  For convenience Form Elements provides a block class which filters it's entire output.  Here is an example of a widget doing that:

**app/code/local/Foo/Bar/etc/widget.xml**
```
<widgets>
    <!-- type is the class Foo_Bar_Block_Widget -->
    <foobar type="foobar/widget">
        <name>Foo Bar Widget</name>
        <parameters>
            <media>
                <visible>1</visible>
                <label>Foo Bar Media</label>
                <type>formelements/adminhtml_renderer_fieldset_element_mediaurl</type>
            </media>
            <template>
                <visible>1</visible>
                <label>Template</label>
                <type>select</type>
                <values>
                    <default>
                        <!-- value is the frontend template path -->
                        <value>foobar/widget.phtml</value>
                        <label>Default template</label>
                    </default>
                </values>
            </template>
        </parameters>
    </foobar>
</widgets>
```

**app/code/local/Foo/Bar/Block/Widget.php**
```
<?php
// only need to extend convenience class
class Foo_Bar_Block_Widget extends Clockworkgeek_Formelements_Block_Template
{}
```

**app/design/frontend/base/default/template/foobar/widget.phtml**
```
<?php
// echo 'media' directive and block class will convert it later
echo $this->getMedia();
```
