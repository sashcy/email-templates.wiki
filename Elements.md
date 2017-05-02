## Button

Use this snippet to add button

```html
<!--[if mso]>
  <v:roundrect xmlns:v="urn:schemas-microsoft-com:vml" 
  xmlns:w="urn:schemas-microsoft-com:office:word" 
  href="ADD URL HERE" style="height:40px;
  v-text-anchor:middle;width:280px;" arcsize="8%" 
  stroke="f" fillcolor="#2E8836">
    <w:anchorlock/>
    <center>
<![endif]-->
	<a class="button" href="ADD URL HERE"><span>Button</span></a>
<!--[if mso]>
    </center>
  </v:roundrect>
<![endif]-->
```

#### <!--[if mso]> Rendering in Outlook with Conditional Comments

Change button height and width `style="height:40px; v-text-anchor:middle; width:280px;"`

Change button url `href="ADD URL HERE"`
