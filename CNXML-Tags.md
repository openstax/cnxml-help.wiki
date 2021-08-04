

<h1 >Introduction to CNXML tags</h1>

<div><a href="#tags">CNXML tag list</a></div>

<table border="0" cellspacing="0" cellpadding="0" id="cnx_eip_help_taglist">
<thead>
<th valign="top">Block Tags</th>

<th valign="top">Inline Tags</th>
<th valign="top">CALS Table Tags</th>
<th valign="top">Media Tags</th>
</thead>
<tbody>
<tr>
<td valign="top">
  <div class="list">
    <ul class="bullet">
      <li class="item"><a href="#content">content</a></li>
      <li class="item"><a href="#section">section</a></li>
      <li class="item"><a href="#para">para</a></li>
      <li class="item"><a href="#example">example</a></li>
      <li class="item"><a href="#exercise">exercise</a>
        <div class="list">                                                          

<ul class="bullet">                                                          

<li class="item"><a href="#problem">problem</a></li>                                                          
<li class="item"><a href="#solution">solution</a></li>                                                          
<li class="item"><a href="#commentary">commentary</a></li>                                                          

</ul>
        </div>
      </li>
      <li class="item"><a href="#rule">rule</a>
        <div class="list">                                                          

<ul class="bullet">                                                          

<li class="item"><a href="#statement">statement</a></li>                                                          
<li class="item"><a href="#proof">proof</a></li>                                                          

</ul>
        </div>
      </li>
      <li class="item"><a href="#definition">definition</a>
        <div class="list">                                                          

<ul class="bullet">                                                          

<li class="item"><a href="#meaning">meaning</a></li>                                                          
<li class="item"><a href="#glossary">glossary</a></li>                                                          
<li class="item"><a href="#seealso">seealso</a></li>                                                          

</ul>
        </div>
      </li>
      <li class="item"><a href="#quote">quote</a></li>
      <li class="item"><a href="#note">note</a></li>
      <li class="item"><a href="#list">list</a>
        <div class="list">                                                          

<ul class="bullet">                                                          

<li class="item"><a href="#item">item</a></li>                                                          

</ul>
        </div>
      </li>
      <li class="item"><a href="#figure">figure</a>
        <div class="list">                                                          

<ul class="bullet">                                                          

<li class="item"><a href="#caption">caption</a></li>                                                          
<li class="item"><a href="#subfigure">subfigure</a></li>                                                          

</ul>
        </div>
      </li>
      <li class="item"><a href="#equation">equation</a></li>
    </ul>
  </div>
</td>
<td valign="top">
  <div class="list">
    <ul class="bullet">
      <li class="item"><a href="#emphasis">emphasis</a></li>
      <li class="item"><a href="#foreign">foreign</a></li>
      <li class="item"><a href="#code">code</a></li>
      <li class="item"><a href="#link">link</a></li>
      <li class="item"><a href="#footnote">footnote</a></li>
      <li class="item"><a href="#cite">cite</a>
        <div class="list">                                                          

<ul class="bullet">                                                          

<li class="item"><a href="#cite-title">cite-title</a></li>                                                          

</ul>
        </div>
      </li>
      <li class="item"><a href="#term">term</a></li>
      <li class="item"><a href="#sub">sub</a></li>
      <li class="item"><a href="#sup">sup</a></li>
      <li class="item"><a href="#title">title</a></li>
      <li class="item"><a href="#label">label</a></li>
      <li class="item"><a href="#space">space</a></li>
      <li class="item"><a href="#newline">newline</a></li>
      <li class="item"><a href="#preformat">preformat</a></li>
    </ul>
  </div>
</td>
<td valign="top">
  <div class="list">
    <ul class="bullet">
      <li class="item"><a href="#table">table</a>
        <div class="list">                                                          

<ul class="bullet">                                                          

<li class="item"><a href="#tgroup">tgroup</a></li>                                                          
<li class="item"><a href="#colspec">colspec</a></li>                                                          
<li class="item"><a href="#spanspec">spanspec</a></li>                                                          
<li class="item"><a href="#thead">thead</a></li>                                                          
<li class="item"><a href="#tfoot">tfoot</a></li>                                                          
<li class="item"><a href="#tbody">tbody</a></li>                                                          
<li class="item"><a href="#row">row</a></li>                                                          
<li class="item"><a href="#entrytbl">entrytbl</a></li>                                                          
<li class="item"><a href="#entry">entry</a></li>                                                          

</ul>
        </div>
      </li>
    </ul>
  </div>
</td>
<td valign="top">
  <div class="list">
    <ul class="bullet">
      <li class="item"><a href="#media">media</a>
        <div class="list">                                                          

<ul class="bullet">                                                          

<li class="item"><a href="#image">image</a></li>                                                          
<li class="item"><a href="#audio">audio</a></li>                                                          
<li class="item"><a href="#video">video</a></li>                                                          
<li class="item"><a href="#java-applet">java-applet</a></li>                                                          
<li class="item"><a href="#download">download</a></li>                                                          
<li class="item"><a href="#labview">labview</a></li>                                                          
<li class="item"><a href="#param">param</a></li>                                                          

</ul>
        </div>
      </li>
    </ul>
  </div>
</td>
</tr>
</tbody>
</table>

<div id="content"><h1 >Using the                                                           

&lt;content&gt; tag                                                          

</h1></div>
  The <code class="codeline">content</code> tag contains all the content 
  information in a document module. It separates the content information 
  from the document metadata. A document may contain only one 
        <code class="codeline">content</code> tag.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para"></p>
<div class="code"><pre class="codeblock"><code>
&lt;content&gt;
  &lt;section id="version"&gt;
    &lt;title&gt;Document History&lt;/title&gt; 
    &lt;list id="p1"&gt;
      &lt;item&gt;
      Release 0.1: Pre-release.
      &lt;/item&gt;
    &lt;/list&gt;
  &lt;/section&gt;
   .
   .
   .
&lt;/content&gt;
        </code></pre></div>

<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="section">section</a>, <a href="example">example</a>, <a href="code">code</a> (block display only), <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="para">para</a>, <a href="definition">definition</a>, <a href="figure">figure</a>, <a href="note">note</a>, <a href="media">media</a> (block display only), <a href="list">list</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>
</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">document</div>

<div id="para"><h1 id="para">Using the                                                           

&lt;para&gt; tag                                                          

</h1></div>
  The <code class="codeline">para</code> tag contains a paragraph of 
  text. The text may contain other CNXML elements and markup.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="para1"&gt;
  Prince Andrei was on duty that day and in 
  constant attendance on the Commander in 
  Chief.
&lt;/para&gt;
&lt;para id="para2"&gt;
  At six o'clock in the evening Kutuzov went 
  to the Emperor's headquarters, and after 
  remaining but a short time with him, went 
  to the Grand Marshal of the Court, Count 
  Tolstoy.  
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p class="para" id="para1">
      Prince Andrei was on duty that day and in constant 
      attendance on the Commander in Chief.                                                          

</p>                                                          

<p class="para" id="para2">
      At six o'clock in the evening Kutuzov went to the Emperor's 
      headquarters, and after remaining but a short time with him, 
      went to the Grand Marshal of the Court, Count Tolstoy.                                                            

</p>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#title">title</a> (one, optional), <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a>, <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, <a href="#definition">definition</a>, <a href="#example">example</a>, <a href="#figure">figure</a>, <a href="#table">table</a>, <a href="#rule">rule</a>, <a href="#equation">equation</a>, <a href="#exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>
</div>

<div id="section"><h1 >Using the                                                           

&lt;section&gt; tag                                                          

</h1></div>
  The <code class="codeline">section</code> tag divides a document into 
  sections, topics, subsections, or subtopics.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;section id="res"&gt;
  &lt;title&gt;Resistor&lt;/title&gt; 
  &lt;para id="para2"&gt;
 .
 .
 .
  &lt;/para&gt;
&lt;/section&gt;
&lt;section id="cap"&gt;
  &lt;title&gt;Capacitor&lt;/title&gt;
  &lt;para id="para3"&gt;
 .
 .
 .
  &lt;/para&gt;
&lt;/section&gt;
&lt;section id="ind"&gt;
  &lt;title&gt;Inductor&lt;/title&gt;
  &lt;para id="para4"&gt;
 .
 .
 .
  &lt;/para&gt;
&lt;/section&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="section" id="res">                                                          

<h3 class="section-header"><strong class="title">Resistor</strong></h3>                                                          

<p class="para" id="para2">
         .
         .
         .                                                          

</p>                                                          

</div>                                                          

<div class="section" id="cap">                                                          

<h3 class="section-header"><strong class="title">Capacitor</strong></h3>                                                          

<p class="para" id="para3">
         .
         .
         .                                                          

</p>                                                          

</div>                                                          

<div class="section" id="ind">                                                          

<h3 class="section-header"><strong class="title">Inductor</strong></h3>                                                          

<p class="para" id="para4">
         .
         .
         .                                                          

</p>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of section. Type can be any user-defined value that reflects the purpose of the section. 
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#para">para</a>, <a href="#code">code</a> (block display only), <a href="#section">section</a>, <a href="#definition">definition</a>, <a href="#example">example</a>, <a href="#figure">figure</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#media">media</a> (block display only), <a href="#list">list</a>, <a href="#table">table</a>, <a href="#rule">rule</a>, <a href="#equation">equation</a>, <a href="#exercise">exercise</a>
</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>
</div>

<div id="code"><h1 >Using the                                                           

&lt;code&gt; tag                                                          

</h1></div>
 The <code class="codeline">code</code> tag is used to insert a line or 
 block of computer code (for example a command) into a document.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="codeexample"&gt;
  Enter the command &lt;code&gt;ls /etc&lt;/code&gt; to
  get a listing of configuration files.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p class="para" id="cd1">                                                          

Enter the command <code class="codeline">ls /etc</code> to                                                          

get a listing of configuration files.                                                          

</p>


<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;code display="block" id="popup"&gt;
   function popUp() {
       var popmsg = 'Hello &amp;amp; goodbye';
       alert($popmsg);
   }
&lt;/code&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="popup" class="code"><pre class="codeblock"><code>
   function popUp() {
       var popmsg = 'Hello &amp; goodbye';
       alert($popmsg);
   }                                                          

</code></pre></div>
      <p id="cnx_eip_help_code_escaping_cdata" class="para">
      Note that ampersand and angle bracket characters (<code class="codeline">&amp;</code>, <code class="codeline">&lt;</code>, and <code class="codeline">&gt;</code>) must be 
        <dfn class="term">escaped</dfn>.  Their escaped equivalents are <code class="codeline">&amp;amp;</code>, <code class="codeline">&amp;lt;</code>, and <code class="codeline">&amp;gt;</code>, respectively.  Alternatively, one can insert <code class="codeline">&lt;![CDATA[</code> before the code text and <code class="codeline">]]&gt;</code> after it to eliminate the need for escaping.
      </p>
<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">inline - The code will be included in the                                                           

current line of text (default).</li>                                                          
<li class="item">block - The code will be set apart from the                                                           

surrounding text. If the display attribute is set to "block", then an id is required.</li>
		    <li class="item">none - The code will not be displayed.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>lang</b> <i>(optional)</i>: 
      
        Defines the language contained within the code block, e.g. "PHP," "Visual C#,"
        or "FORTRAN."
        </li>
<li class="item">
<b>id</b> <i>(required for block display code)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a> (block display only), <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, <a href="#caption">caption</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#title">title</a> (one, optional), <a href="#label">label</a> (one, optional), <a href="#preformat">preformat</a> (code must be block display), <a href="#para">para</a>, <a href="#cite-title">cite-title</a>, <a href="#cite">cite</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a> (code must be block display), <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a> (code must be block display), <a href="#item">item</a>, <a href="#code">code</a>, <a href="#figure">figure</a>, <a href="#subfigure">subfigure</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>, <a href="#content">content</a> (code must be block display), <a href="#section">section</a> (code must be block display), <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>
<div id="list"><h1 >Using the                                                           

&lt;list&gt; tag                                                          

</h1></div>
  The <code class="codeline">list</code> tag is used to organize items 
  into a list. Lists can be either inline or block, and the element
  offers a variety of different attributes that control the display and
  behavior of the list.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;list id="grocerylist"&gt;
  &lt;title&gt;Grocery List&lt;/title&gt;
  &lt;item&gt;Milk&lt;/item&gt;
  &lt;item&gt;Eggs&lt;/item&gt;
  &lt;item&gt;Sugar&lt;/item&gt;
&lt;/list&gt; 
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="grocerylist" class="list">                                                          

<h2 class="list-header"><strong class="title">Grocery List</strong></h2>                                                          

<ul class="bullet">                                                          

<li class="item">Milk </li>                                                          
<li class="item">Eggs </li>                                                          
<li class="item">Sugar</li>                                                          

</ul>                                                          

</div>


<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;list id="write-numbers-list"
      list-type="enumerated"
      start-value="50"
      mark-suffix=":"
      item-sep="."&gt;
  &lt;title&gt;How to Write Some Numbers&lt;/title&gt;
  &lt;item&gt;Fifty&lt;/item&gt; 
  &lt;item&gt;Fifty-one&lt;/item&gt; 
  &lt;item&gt;Fifty-two&lt;/item&gt;
&lt;/list&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
        <div class="list" id="write-numbers-list">                                                          

<h5 class="list-header"><strong class="title">How to Write Some Numbers</strong></h5>                                                          

<ol class="other">                                                          

<li class="item" value="50">
<span class="item-decoration">50:</span> Fifty. </li>                                                          
<li class="item">
<span class="item-decoration">51:</span> Fifty-one. </li>                                                          
<li class="item">
<span class="item-decoration">52:</span> Fifty-two.</li>                                                          

</ol>
        </div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>list-type</b> <i>(optional)</i>: 
                                                                

Defines the type of list: Ordered, unordered, or bulleted by <a href="#label">label</a>s on each of the items.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">bulleted - Bullets the list of items (default).</li>                                                          
<li class="item">enumerated - Creates a list in which each item is numbered in order.</li>                                                          
<li class="item">labeled-item - Creates a list ordered by user-specified <a href="#label">label</a>s.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>bullet-style</b> <i>(optional)</i>: 
                                                                

Changes the bullet character in front of each list item.  Currently, the supported values are                                                          

"bullet" (default), "open-circle", "pilcrow", "rpilcrow", "asterisk", "dash", "section", literal text, and "none".
        </li>
<li class="item">
<b>number-style</b> <i>(optional)</i>: 
                                                                

The numeric system used to display an enumerated list. Currently, the supported values are
		  "arabic" (default), "upper-alpha", "lower-alpha", "upper-roman", and "lower-roman".
        </li>
<li class="item">
<b>start-value</b> <i>(optional)</i>: 
                                                                

The value at which an enumerated list begins incrementing (default is "1"). Must be a positive integer,                                                          

even for alphabetic or Roman numeral lists.
        </li>
<li class="item">
<b>mark-prefix</b> <i>(optional)</i>: 
                                                                

Adds text before each list item mark (e.g. a bullet in a bulleted list, or a                                                          

number in an enumerated list).  The default is nothing for all list                                                          

types.
        </li>
<li class="item">
<b>mark-suffix </b> <i>(optional)</i>: 
                                                                

Adds text after each list item mark (e.g. a bullet in a bulleted list, or a                                                          

number in an enumerated list).  The default is "." for enumerated lists, ":" for labeled-item lists,                                                           

and nothing for other list types.
        </li>
<li class="item">
<b>item-sep</b> <i>(optional)</i>: 
                                                                

The character used between list items.  The default is ";" for inline lists                                                          

and nothing for block lists.
        </li>
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">block - The list will be set apart from the surrounding text (default).                                                           

If the display attribute is set to "block" or is absent, then an id is required.</li>                                                          
<li class="item">inline - The list will be included in the                                                           

current line of text.</li>                                                          
<li class="item">none - The list will not be displayed.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of list. Type can be any user-defined value that reflects the purpose of the list.
        </li>
<li class="item">
<b>id</b> <i>(optional for inline display lists)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#item">item</a> (one or more, required)</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>, <a href="#label">label</a>, <a href="#title">title</a>, <a href="#cite-title">cite-title</a>, <a href="#cite">cite</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#foreign">foreign</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="item"><h1 >Using the                                                           

&lt;item&gt; tag                                                          

</h1></div>  
    The <code class="codeline">item</code> tag is used to specify an item 
    of a list. It appears only as the child of <a href="list" >list</a> 
    tags.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;list id='forces-list'&gt;
  &lt;title&gt;Four fundamental forces&lt;/title&gt;
  &lt;item&gt;Electromagnetism&lt;/item&gt; 
  &lt;item&gt;Gravity&lt;/item&gt; 
  &lt;item&gt;Strong nuclear force&lt;/item&gt;
  &lt;item&gt;Weak nuclear force&lt;/item&gt;
&lt;/list&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="list" id="forces-list">                                                          

<h2 class="list-header">                                                          

<strong class="title">Four fundamental forces</strong>                                                          

</h2>                                                          

<ul class="bullet">                                                          

<li class="item">Electromagnetism </li>                                                          
<li class="item">Gravity </li>                                                          
<li class="item">Strong nuclear force </li>                                                          
<li class="item">Weak nuclear force</li>                                                          

</ul>                                                          

</div> 


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="label">label</a> (one, optional), <a href="para">para</a>, <a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="media">media</a>, <a href="footnote">footnote</a>, <a href="link">link</a>, <a href="newline">newline</a>, <a href="space">space</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="list">list</a></div>

<div id="equation"><h1 >Using the                                                           

&lt;equation&gt; tag                                                          

</h1></div>
    The <code class="codeline">equation</code> tag is used to set off 
    equations in CNXML documents by using the Math Mark-up Language 
    (MathML) or embedded media to display math.
        <div class="note">                                                          

<h2 class="note-header">                                                          

<span class="cnx_label">Note:</span>                                                          

</h2> 
        You are strongly encouraged to use                                                           

<code class="codeline">equation</code> with <a href="#http://cnx.org/content/m9008/latest/" target="_blank" class="link">Content MathML</a> 
        tags when you want to display mathematical formulas or 
        equations in your CNXML document.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;equation id="simpleaddmathml"&gt;
  &lt;title&gt;Addition using MathML&lt;/title&gt;
  &lt;m:math&gt;
    &lt;m:apply&gt;
      &lt;m:eq/&gt;
      &lt;m:apply&gt;
        &lt;m:plus/&gt;                                                          

&lt;m:cn&gt;1&lt;/m:cn&gt;                                                          

&lt;m:cn&gt;2&lt;/m:cn&gt;
        &lt;/m:apply&gt;
      &lt;m:cn&gt;3&lt;/m:cn&gt;
    &lt;/m:apply&gt;
  &lt;/m:math&gt;
&lt;/equation&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="simpleaddmathml" class="equation">                                                          

<h3 class="equation-header">                                                          

<strong class="name">Addition using MathML</strong>                                                          

</h3>                                                          

<math display="inline" mml="http://www.w3.org/1998/Math/MathML" m="http://www.w3.org/1998/Math/MathML">                                                          

<semantics>                                                          

<mrow>                                                          

<mrow xmlns="http://www.w3.org/1998/Math/MathML">                                                            

<mrow>                                                            

  <mn>1</mn>                                                            

  <mo>+</mo>                                                            

  <mn>2</mn>                                                            

</mrow>                                                            

<mo>=</mo>                                                            

<mn>3</mn>                                                          

</mrow>                                                          

</mrow>                                                          

<!--                                                          

<annotation-xml encoding="MathML-Content">                                                            

<apply>                                                            

  <eq></eq>                                                            

  <apply>                                                            

    <plus></plus>                                                            

    <cn>1</cn>                                                            

    <cn>2</cn>                                                            

  </apply>                                                            

  <cn>3</cn>                                                            

</apply>                                                          

</annotation-xml>                                                          

-->                                                          

</semantics>                                                          

</math>                                                          

<span class="equation-number">(1)</span>                                                          

</div>


<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;equation id="simpleaddplain"&gt;
  &lt;title&gt;Addition without MathML&lt;/title&gt;
  1 + 2 = 3
&lt;/equation&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="simpleaddplain" class="equation">                                                          

<h3 class="equation-header">                                                          

<strong class="name">                                                            

Addition without MathML                                                          

</strong>                                                          

</h3>                                                          

1 + 2 = 3                                                          

<span class="equation-number">(2)</span>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
      
      Defines the type of equation in order to give specialized control over numbering.                                                          

Equations of the same type are numbered in series (i.e., Equation (1), Equation (2)...).                                                          

Type can be used in conjunction with <a href="#label">label</a> so that equations of each                                                          

user-defined type appear with their own label. Type can be any user-defined value that                                                           

reflects the purpose of the equation.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">First, <code class="codeline">equation</code> may contain an optional <a href="#label">label</a> tag.
        Next, it may contain an optional <a href="#title">title</a> tag. Finally, <code class="codeline">equation</code>
        must contain either <a href="#media">media</a>, MathML, or Unicode Text.</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>
</div>
<div id="note"><h1 >Using the                                                           

&lt;note&gt; tag                                                          

</h1></div>
        The <code class="codeline">note</code> tag is used to add additional 
        information that is related to text in a CNXML document, which 
        you may want set apart from the current body of text. These 
        notes can be points of information, cautions, warnings, and so 
        on.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="acids"&gt;
  Chemistry lab was always a lot of fun. We played 
  with a lot of chemicals such as Sulfuric and 
  Hydrochloric acid. 
  &lt;note type="warning" id="dangerous"&gt;
    Sulfuric and Hydrochloric Acid are very 
    dangerous. Please handle with caution.
  &lt;/note&gt;
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="para" id="acids">                                                          

Chemistry lab was always a lot of fun. We                                                           

played with a lot of chemicals such as                                                           

Sulfuric and Hydrochloric acid.                                                           

<div class="note" id="dangerous">                                                          

<h3 class="note-header">                                                          

<span class="cnx_label">Warning: </span>                                                          

</h3>                                                          

Sulfuric and Hydrochloric                                                           

Acid are very dangerous.                                                           

Please handle with caution.                                                          

</div>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">block - The note will be set apart from the surrounding text (default).                                                          

If the display attribute is set to "block" or is absent, then an id is required.                                                          

</li>                                                          
<li class="item">inline - The note will be included in the current line of text.                                                          

</li>                                                          
<li class="item">none - The note will not be displayed.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of note in order to give specialized control over numbering.                                                          

Notes of the same type are numbered in series (i.e., Note 1, Rule 2...).
	  Type can be any user-defined value, but specially supported values ("note", "aside",                                                           

"warning", "tip", and "important") will auto-generate a label corresponding to that type.
        </li>
<li class="item">
<b>id</b> <i>(optional for inline display notes)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#para">para</a>, <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a> (block display only), <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a> (block display only), <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, <a href="#definition">definition</a>, <a href="#example">example</a>, <a href="#figure">figure</a>, <a href="#table">table</a>, <a href="#rule">rule</a>, <a href="#equation">equation</a>, <a href="#exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#foreign">foreign</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>
<div id="exercise"><h1 >Using the                                                           

&lt;exercise&gt; tag                                                          

</h1></div>
  The <code class="codeline">exercise</code> tag is used to present a 
  question or task to the reader, with an optional answer hidden 
  from view until the reader wants to reveal it. The question or 
  task is contained within a <a href="#problem">problem</a> tag and the 
  answer is contained within a <a href="#solution">solution</a> tag, both of 
  which are inside the <code class="codeline">exercise</code> tag. 

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;exercise id="texas-exercise"&gt;
  &lt;problem id="texas-problem"&gt;
    &lt;para id="texas-problem-para"&gt;
      What is the capital of Texas?
    &lt;/para&gt;
  &lt;/problem&gt;
  &lt;solution id="texas-solution"&gt;
    &lt;para id="texas-solution-para"&gt;
      Austin is the capital of Texas.
    &lt;/para&gt;
  &lt;/solution&gt;
&lt;/exercise&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="exercise" id="texas-exercise">
<h3 class="exercise-header">                                                          

<span class="cnx_label">Exercise 1</span>
</h3>                                                          

<div class="problem" id="texas-problem">                                                          

<p class="para" id="texas-problem-para">                                                            

 What is the capital of Texas?                                                          

</p>                                                          

</div>                                                          

<div class="solution" id="texas-solution" style="display: none;">                                                          

<h4 class="solution-header"><span class="cnx_label">Solution</span></h4>                                                          

<p class="para" id="texas-solution-para">                                                            

 Austin is the capital of Texas.                                                          

</p>                                                          

</div>                                                          

<div class="solution-toggles" style="display: block;">
<a href="#" onclick="toggleSolution('texas-exercise',1); return false;"><span class="solution-toggle">                                                            

  [                                                            

  Show Solution                                                            

  ]                                                          

</span><span class="solution-toggle" style="display: none;">                                                            

  [                                                             

  Hide Solution                                                            

  ]                                                          

</span></a>                                                          

</div>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>print-placement</b> <i>(optional)</i>: 
                                                                

Determines where the exercise will be placed relative to other content in the PDF version of the document.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">end - When viewing the PDF version of the content, the exercise will                                                          

be moved to the end of the chapter (default, except for an <code class="codeline">exercise</code> contained in an                                                             

<a href="#example">example</a>).</li>                                                          
<li class="item">here - The exercise will be displayed inline with the rest of the text (default for an exercise                                                           

contained in an <a href="#example">example</a>).</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of exercise in order to give specialized control over numbering.                                                          

Exercises of the same type are labeled in series (i.e., Exercise 1, Exercise 2...).                                                          

Type can be used in conjunction with <a href="#label">label</a> so that exercises of each                                                          

user-defined type appear with their own label. Type can be any user-defined value                                                          

that reflects the purpose of the exercise.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#problem">problem</a> (one, required), <a href="#solution">solution</a> (zero or more), <a href="#commentary">commentary</a> (one, optional)</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#entry">entry</a>, <a href="#content">content</a>, <a href="#section">section</a>, <a href="#example">example</a>, <a href="#meaning">meaning</a>, <a href="#proof">proof</a>, <a href="#statement">statement</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>
</div>
<div id="problem"><h1 >Using the                                                           

&lt;problem&gt; tag                                                          

</h1></div>
  The <code class="codeline">problem</code> tag is used to present a 
  question or task to the reader. The 
        <code class="codeline">problem</code> and optional 
        <a href="solution" >solution</a> tags appear inside the 
        <a href="exercise" >exercise</a> tag to present a question or task and an 
  answer, respectively, to the reader. 

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
       <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;exercise id="texas-exercise"&gt;
  &lt;problem id="texas-problem"&gt;
    &lt;para id="texas-problem-para"&gt;
      What is the capital of Texas?
    &lt;/para&gt;
  &lt;/problem&gt;
  &lt;solution id="texas-solution"&gt;
    &lt;para id="texas-solution-para"&gt;
      Austin is the capital of Texas.
    &lt;/para&gt;
  &lt;/solution&gt;
&lt;/exercise&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="exercise" id="texas-exercise">
<h3 class="exercise-header">                                                          

<span class="cnx_label">Exercise 1</span>
</h3>                                                          

<div class="problem" id="texas-problem">                                                          

<p class="para" id="texas-problem-para">                                                            

 What is the capital of Texas?                                                          

</p>                                                          

</div>                                                          

<div class="solution" id="texas-solution" style="display: none;">                                                          

<h4 class="solution-header"><span class="cnx_label">Solution</span></h4>                                                          

<p class="para" id="texas-solution-para">                                                            

 Austin is the capital of Texas.                                                          

</p>                                                          

</div>                                                          

<div class="solution-toggles" style="display: block;">
<a href="#" onclick="toggleSolution('texas-exercise',1); return false;"><span class="solution-toggle">                                                            

  [                                                            

  Show Solution                                                            

  ]                                                          

</span><span class="solution-toggle" style="display: none;">                                                            

  [                                                             

  Hide Solution                                                            

  ]                                                          

</span></a>                                                          

</div>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of problem. Type can be any user-defined value                                                          

that reflects the purpose of the problem.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="label">label</a> (one, optional), <a href="title">title</a> (one, optional), <a href="section">section</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="media">media</a>, <a href="list">list</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, <a href="para">para</a>
</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="exercise">exercise</a></div>

<div id="solution"><h1 >Using the                                                           

&lt;solution&gt; tag                                                          

</h1></div>
  The <code class="codeline">solution</code> tag is used to reveal the 
  answer to a question presented to the reader. The 
        <a href="problem" >problem</a> and optional 
        <code class="codeline">solution</code> tags appear inside the <a href="exercise" >exercise</a> 
  tag to present a question or task and an answer, respectively, 
  to the reader. 

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;exercise id="texas-exercise"&gt;
  &lt;problem id="texas-problem"&gt;
    &lt;para id="texas-problem-para"&gt;
      What is the capital of Texas?
    &lt;/para&gt;
  &lt;/problem&gt;
  &lt;solution id="texas-solution"&gt;
    &lt;para id="texas-solution-para"&gt;
      Austin is the capital of Texas.
    &lt;/para&gt;
  &lt;/solution&gt;
&lt;/exercise&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="exercise" id="texas-exercise">
<h3 class="exercise-header">                                                          

<span class="cnx_label">Exercise 1</span>
</h3>                                                          

<div class="problem" id="texas-problem">                                                          

<p class="para" id="texas-problem-para">                                                            

 What is the capital of Texas?                                                          

</p>                                                          

</div>                                                          

<div class="solution" id="texas-solution" style="display: none;">                                                          

<h4 class="solution-header"><span class="cnx_label">Solution</span></h4>                                                          

<p class="para" id="texas-solution-para">                                                            

 Austin is the capital of Texas.                                                          

</p>                                                          

</div>                                                          

<div class="solution-toggles" style="display: block;">
<a href="#" onclick="toggleSolution('texas-exercise',1); return false;"><span class="solution-toggle">                                                            

  [                                                            

  Show Solution                                                            

  ]                                                          

</span><span class="solution-toggle" style="display: none;">                                                            

  [                                                             

  Hide Solution                                                            

  ]                                                          

</span></a>                                                          

</div>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>print-placement</b> <i>(optional)</i>: 
                                                                

Determines where the solution will be placed relative to other content in the PDF version of the document.  Setting the                                                           

"print-placement" value on <code class="codeline">solution</code> can be useful for overriding the value of "print-placement" set                                                           

in <a href="exercise" >exercise</a> if the exercise has more than one <code class="codeline">solution</code>.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">end - When viewing the PDF version of the content, the exercise will                                                          

be moved to the end of the chapter (default, except for an <code class="codeline">exercise</code> contained in an                                                             

<a href="example" >example</a>).</li>                                                          
<li class="item">here - The exercise will be displayed inline with the rest of the text (default for an exercise                                                           

contained in an <a href="example" >example</a>).</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of solution. Type can be any user-defined value                                                          

that reflects the purpose of the solution.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="label">label</a> (one, optional), <a href="title">title</a> (one, optional), <a href="section">section</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="media">media</a>, <a href="list">list</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, <a href="para">para</a>
</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="exercise">exercise</a></div>

<div id="commentary"><h1 >Using the                                                           

&lt;commentary&gt; tag                                                          

</h1></div>
      The <code class="codeline">commentary</code> tag is used to provide supplementary
      commentary for exercises and their solutions. This commentary is 
      associated with the exercise itself and may present itself in the 
      form of a follow-up question, explanation, or variation of the 
      exercise.  

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;exercise id="gravity-exercise"&gt;
  &lt;problem id="gravity-problem"&gt;
    &lt;para id="prob_1"&gt;
      If a golf ball and a feather were dropped at 
      the same time from 10 feet, which would 
      strike the ground first?
    &lt;/para&gt;
  &lt;/problem&gt;
  &lt;solution id="gravity-solution"&gt;
    &lt;para id="sol_1"&gt;
      The golf ball would hit the ground first.
    &lt;/para&gt;
  &lt;/solution&gt;
  &lt;commentary id="gravity-commentary" 
    type="follow-up"&gt;
      How would this problem have been different
      if the experiment was conducted in a vacuum?
  &lt;/commentary&gt;
&lt;/exercise&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="gravity-exercise" class="exercise">                                                          

<h2 class="exercise-header">                                                          

<span class="cnx_label">Exercise 1</span>                                                          

</h2>                                                          

<div id="gravity-problem" class="problem">                                                          

<div id="prob_1" class="para">                                                          

If a golf ball and a feather were                                                          

dropped at the same time from 10 feet,                                                          

which would strike the ground first?                                                          

</div>                                                          

</div>                                                          

<div id="gravity-solution" class="solution" style="display: none;">                                                          

<h3 class="solution-header">                                                          

<span class="cnx_label">Solution</span>                                                          

</h3>                                                          

<div id="sol_1" class="para">                                                          

The golf ball would hit the ground first.                                                          

</div>                                                          

</div>                                                          

<div class="solution-toggles">                                                          

<a onclick="toggleSolution('gravity-exercise',1); return false;" href="#">                                                          

<span class="solution-toggle">                                                          

[                                                          

Show Solution                                                          

]                                                          

</span><span style="display: none;" class="solution-toggle">                                                          

[                                                           

Hide Solution                                                          

]                                                          

</span>                                                          

</a>                                                          

</div>                                                          

<div id="gravity-commentary" class="commentary">                                                          

How would this problem have been different                                                          

if the experiment was conducted in a vacuum?                                                          

</div>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
      
        Defines the type of commentary.  Type can be any user-defined value that reflects the purpose of the commentary. 
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="label">label</a> (one, optional), <a href="title">title</a> (one, optional), <a href="para">para</a>, <a href="term">term</a>, <a href="cite-title">cite-title</a>, <a href="cite">cite</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="media">media</a>, <a href="footnote">footnote</a>, <a href="newline">newline</a>, <a href="link">link</a>, <a href="space">space</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="exercise">exercise</a></div>
<div id="example"><h1 >Using the                                                           

&lt;example&gt; tag                                                          

</h1></div>
      The <code class="codeline">example</code> tag is used to contain an 
      example of something. This is especially useful in connection 
      with the <a href="#definition">definition</a> tag where it can be used to 
      give an example of the <a href="#meaning">meaning</a> of a 
        <a href="#term">term</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;example id="lincoln-example"&gt;
  &lt;para id="lincoln-para"&gt;
    The Lincoln Memorial is an example of a monument.
  &lt;/para&gt;    
&lt;/example&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
<div class="example" id="lincoln-example">
<h3 class="example-header">
<span class="cnx_label">Example 1</span>
</h3>
<p class="para" id="lincoln-para">
    The Lincoln Memorial is an example of a monument.
  </p>
  </div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of example in order to give specialized control over numbering.                                                          

Examples of the same type are labeled in series (i.e., Example 1, Example 2...).                                                          

Type can be used in conjunction with <a href="#label">label</a> so that examples of each                                                          

user-defined type appear with their own label. Type can be any user-defined value                                                           

that reflects the purpose of the example.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#section">section</a>, <a href="#definition">definition</a>, <a href="#example">example</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#media">media</a>, <a href="#list">list</a>, <a href="#table">table</a>, <a href="#rule">rule</a>, <a href="#equation">equation</a>, <a href="#exercise">exercise</a>, <a href="#para">para</a>
</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#definition">definition</a>, <a href="#meaning">meaning</a>, <a href="#rule">rule</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>
</div>

<div id="table"><h1 >Using the                                                           

&lt;table&gt; tag                                                          

</h1></div>
  The <code class="codeline">table</code> tag marks beginning of a table.  
  CNXML uses the <a href="#http://www.oasis-open.org/specs/a502.htm" target="_blank" class="link">CALS Table 
  Model</a> for including tables in CNXML documents.  For a 
  more complete description of the CALS Table consult the <a href="#http://www.oasis-open.org/specs/a502.htm" target="_blank" class="link">CALS Table 
  Model Spec</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="report_card" summary="The first column 
    lists each course. Each row in the second column 
    delineates a semester. The corresponding row in
    the third column shows that semester's grade.  
    The footer tallies the student's average."&gt;
  &lt;title&gt;Report card&lt;/title&gt;
  &lt;tgroup cols="3"&gt;
    &lt;colspec colnum="1" colname="c1" /&gt;
    &lt;colspec colnum="2" colname="c2" /&gt;
    &lt;colspec colnum="3" colname="c3" /&gt;
    &lt;thead&gt;
      &lt;row&gt;
        &lt;entry&gt;Course&lt;/entry&gt;
        &lt;entry&gt;Semester&lt;/entry&gt;
        &lt;entry&gt;Grade&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/thead&gt;
    &lt;tfoot&gt;
      &lt;row&gt;
        &lt;entry namest="c1" nameend="c2"&gt;                                                          

Average:
        &lt;/entry&gt;
        &lt;entry&gt;85.5%&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tfoot&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry morerows="1"&gt;Biology&lt;/entry&gt;
        &lt;entry&gt;1&lt;/entry&gt;
        &lt;entry&gt;86%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;2&lt;/entry&gt;
        &lt;entry&gt;91%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry morerows="1"&gt;English&lt;/entry&gt;
        &lt;entry&gt;1&lt;/entry&gt;
        &lt;entry&gt;87%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;2&lt;/entry&gt;
        &lt;entry&gt;78%&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="report_card" class="table">                                                          

<table style="border: 1px solid ;" summary="The first column lists each course. Each row in the second column delineates a semester. The corresponding row in the third column shows that semester's grade.  The footer tallies the student's average." align="center" cellpadding="0" cellspacing="0">                                                          

<caption class="table-text" align="bottom">                                                          

<span class="cnx_label">Table 1: </span>                                                          

<strong class="title">Report card</strong>                                                          

</caption>                                                          

<thead valign="bottom">                                                          

<tr>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Course</th>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Semester</th>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">Grade</th>                                                          

</tr>                                                          

</thead>                                                          

<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;" rowspan="2">Biology</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">1</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">86%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">2</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">91%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;" rowspan="2">English</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">1</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">87%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">2</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">78%</td>                                                          

</tr>                                                          

</tbody>                                                          

<tfoot valign="top">                                                          

<tr>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: left ! important;" colspan="2">                                                            

Average:                                                          

</th>                                                          

<th style="border: 0 none  ! important; text-align: left ! important;">85.5%</th>                                                          

</tr>                                                          

</tfoot>                                                          

</table>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>summary</b> <i>(required)</i>: 
      
      The table summary should describe the main purpose of the table 
      and explain its overall structure. The contents of the 
      summary will not show on the screen, but can be used to 
      help visually impaired readers that are listening to the 
      content understand the table.
        </li>
<li class="item">
<b>frame</b> <i>(optional)</i>: 
      
      Position of lines drawn around table.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">all - All sides of the table (default).</li>                                                          
<li class="item">sides - Left and right.</li>                                                          
<li class="item">top - Above the first row.</li>                                                          
<li class="item">bottom - After the last row.</li>                                                          
<li class="item">topbot - Top and bottom.</li>                                                          
<li class="item">none - None of the above.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>colsep</b> <i>(optional)</i>: 
      
      Sets whether the internal column rulings are displayed or not (ignored for the rightmost column of the 
      <code class="codeline">table</code>, where the "frame" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display column rulings.</li>                                                          
<li class="item">any positive integer - Display column rulings.</li>                                                          

</ul></div>
      Default is "1".
        </li>
<li class="item">
<b>rowsep</b> <i>(optional)</i>: 
      
      Sets whether the internal row rulings are displayed or not (ignored for the last <a href="#row">row</a> of the 
      <code class="codeline">table</code>, where the "frame" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display column rulings.</li>                                                          
<li class="item">any positive integer - Display column rulings.</li>                                                          

</ul></div>
      Default is "1".
        </li>
<li class="item">
<b>pgwide</b> <i>(optional)</i>: 
      
      Determines the available width of the table.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Maximum width of the table is the galley 
        width (default).</li>                                                          
<li class="item">any positive integer - The width of the table is the 
        entire width of the page.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#tgroup">tgroup</a> (one or more, required), <a href="#caption">caption</a> (one, optional)</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#figure">figure</a>, <a href="#subfigure">subfigure</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>
</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;tgroup&gt; tag                                                          

</h1></div>
  The <code class="codeline">tgroup</code> tag identifies a new portion 
  of a <a href="table">table</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="report_card" summary="The first column 
    lists each course. Each row in the second column 
    delineates a semester. The corresponding row in
    the third column shows that semester's grade.  
    The footer tallies the student's average."&gt;
  &lt;title&gt;Report card&lt;/title&gt;
  &lt;tgroup cols="3"&gt;
    &lt;colspec colnum="1" colname="c1" /&gt;
    &lt;colspec colnum="2" colname="c2" /&gt;
    &lt;colspec colnum="3" colname="c3" /&gt;
    &lt;thead&gt;
      &lt;row&gt;
        &lt;entry&gt;Course&lt;/entry&gt;
        &lt;entry&gt;Semester&lt;/entry&gt;
        &lt;entry&gt;Grade&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/thead&gt;
    &lt;tfoot&gt;
      &lt;row&gt;
        &lt;entry namest="c1" nameend="c2"&gt;                                                          

Average:
        &lt;/entry&gt;
        &lt;entry&gt;85.5%&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tfoot&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry morerows="1"&gt;Biology&lt;/entry&gt;
        &lt;entry&gt;1&lt;/entry&gt;
        &lt;entry&gt;86%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;2&lt;/entry&gt;
        &lt;entry&gt;91%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry morerows="1"&gt;English&lt;/entry&gt;
        &lt;entry&gt;1&lt;/entry&gt;
        &lt;entry&gt;87%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;2&lt;/entry&gt;
        &lt;entry&gt;78%&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="report_card" class="table">                                                          

<table style="border: 1px solid ;" summary="The first column lists each course. Each row in the second column delineates a semester. The corresponding row in the third column shows that semester's grade.  The footer tallies the student's average." align="center" cellpadding="0" cellspacing="0">                                                          

<caption class="table-text" align="bottom">                                                          

<span class="cnx_label">Table 1: </span>                                                          

<strong class="title">Report card</strong>                                                          

</caption>                                                          

<thead valign="bottom">                                                          

<tr>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Course</th>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Semester</th>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">Grade</th>                                                          

</tr>                                                          

</thead>                                                          

<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;" rowspan="2">Biology</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">1</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">86%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">2</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">91%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;" rowspan="2">English</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">1</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">87%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">2</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">78%</td>                                                          

</tr>                                                          

</tbody>                                                          

<tfoot valign="top">                                                          

<tr>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: left ! important;" colspan="2">                                                            

Average:                                                          

</th>                                                          

<th style="border: 0 none  ! important; text-align: left ! important;">85.5%</th>                                                          

</tr>                                                          

</tfoot>                                                          

</table>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>cols</b> <i>(required)</i>: 
      
    Number of columns in the tgroup.  Must be a positive integer.
        </li>
<li class="item">
<b>colsep</b> <i>(optional)</i>: 
      
    Sets whether the internal column rulings are displayed or not (ignored for the rightmost column of the <a href="table">table</a>, where 
    the "frame" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display column rulings.</li>                                                          
<li class="item">any other integer - Display column rulings.</li>                                                          

</ul></div>
    Default comes from the "colsep" value in <a href="table">table</a>, if any, 
    otherwise it is "1".
        </li>
<li class="item">
<b>rowsep</b> <i>(optional)</i>: 
      
    Sets whether the internal row rulings are displayed or not (ignored for the last <a href="row">row</a> of the <a href="table">table</a>, where 
    the "frame" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display row rulings.</li>                                                          
<li class="item">any other integer - Display row rulings.</li>                                                          

</ul></div>
    Default comes from the "rowsep" value in <a href="table">table</a>, if any. 
    Otherwise it is "1".
        </li>
<li class="item">
<b>align</b> <i>(optional)</i>: 
      
    Sets how the text will be aligned.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">left - Left aligned (default).</li>                                                          
<li class="item">right - Right aligned.</li>                                                          
<li class="item">center - Center aligned.</li>                                                          
<li class="item">justify - Right and left aligned.</li>                                                          
<li class="item">char - Aligns to the leftmost occurrence of the value of the char attribute.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>char</b> <i>(optional)</i>: 
      
    The character used in the align attribute.  Default is no aligning character.
        </li>
<li class="item">
<b>charoff</b> <i>(optional)</i>: 
      
    The pertcentage of the column width to the left of the char 
    used in the align attribute.  Default is "50".
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="colspec">colspec</a> (zero or more), <a href="spanspec">spanspec</a> (zero or more), <a href="thead">thead</a> (zero or one), <a href="tfoot">tfoot</a> (zero or one), <a href="tbody">tbody</a> (one, required)</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="table">table</a></div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;colspec&gt; tag                                                          

</h1></div>
  The <code class="codeline">colspec</code> tag specifies a column of a 
        <a href="table">table</a> or <a href="entrytbl">entrytbl</a>

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="myers_briggs" summary="Chart of 
    Myers-Briggs types, with each column representing 
    opposite ends of the four dichotomies."&gt;
  &lt;tgroup cols="2" align="center"&gt;
    &lt;colspec colname="col1" colnum="1" /&gt;
    &lt;colspec colname="col2" colnum="2" /&gt;
    &lt;thead&gt;
      &lt;row&gt;
        &lt;entry namest="col1" nameend="col2"&gt;                                                          

Dichotomies
        &lt;/entry&gt;
      &lt;/row&gt;
    &lt;/thead&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry&gt;Extroverted&lt;/entry&gt;
        &lt;entry&gt;Introverted&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Sensing&lt;/entry&gt;
        &lt;entry&gt;iNtuition&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Thinking&lt;/entry&gt;
        &lt;entry&gt;Feeling&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Judging&lt;/entry&gt;
        &lt;entry&gt;Perceiving&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="table" id="myers_briggs"><table cellspacing="0" cellpadding="0" align="center" summary="Chart of Myers-Briggs types, with each column representing opposite ends of the four dichotomies." style="border: 1px solid ;">
<caption align="bottom" class="table-text"><span class="cnx_label">Table 1</span></caption>
<thead valign="bottom">                                                          

<tr>                                                          

<th colspan="2" style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">                                                          

Dichotomies                                                          

</th>                                                          

</tr>                                                          

</thead>
<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Extroverted</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">Introverted</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Sensing</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">iNtuition</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Thinking</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">Feeling</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: center ! important;">Judging</td>                                                          

<td style="border: 0 none  ! important; text-align: center ! important;">Perceiving</td>                                                          

</tr>                                                          

</tbody>
</table></div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>colnum</b> <i>(optional)</i>: 
      
    Number of the column.  Must be a positive integer.
        </li>
<li class="item">
<b>colname</b> <i>(optional)</i>: 
      
    Name of the column (for reference by <a href="entry">entry</a> and                                                           

<a href="entrytbl">entrytbl</a>).
        </li>
<li class="item">
<b>colwidth</b> <i>(optional)</i>: 
      
    The width of the column.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">a proportional measure (i.e., number*) - "5*" means five times the proportion.</li>                                                          
<li class="item">a fixed measure (i.e., a number followed by units) - "3pt" means 3 points.</li>
<!--                                                          

<value name="a mixed measure">5*+3pt means five times the proportion plus 3 points.</value>
-->                                                          

</ul></div>
    Default is "1*".
        </li>
<li class="item">
<b>colsep</b> <i>(optional)</i>: 
      
    Sets whether the internal column rulings are displayed or not (ignored for the rightmost column of a <a href="table">table</a>, where the 
    "frame" value applies, and for the rightmost column of an <a href="entrytbl">entrytbl</a>, where the <a href="entrytbl">entrytbl</a>'s 
    "colsep" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display column rulings.</li>                                                          
<li class="item">any other integer - Display column rulings.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "colsep" value (<a href="entrytbl">entrytbl</a>, if any, or 
    <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>rowsep</b> <i>(optional)</i>: 
      
    Sets whether the internal row rulings are displayed or not (ignored for the last <a href="row">row</a> of the <a href="table">table</a>, where 
    the "frame" value applies, and for the last <a href="row">row</a> of an <a href="entrytbl">entrytbl</a>, where the <a href="entrytbl">entrytbl</a>'s 
    "rowsep" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display row rulings.</li>                                                          
<li class="item">any other integer - Display row rulings.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "rowsep" value (<a href="entrytbl">entrytbl</a>, if any, or 
    <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>align</b> <i>(optional)</i>: 
      
    Sets how the text will be aligned.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">left - Left aligned.</li>                                                          
<li class="item">right - Right aligned.</li>                                                          
<li class="item">center - Center aligned.</li>                                                          
<li class="item">justify - Right and left aligned.</li>                                                          
<li class="item">char - Aligns to the leftmost occurrence of the value of the char attribute.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>char</b> <i>(optional)</i>: 
      
    The character used in the align attribute.  
    Default is implied from the nearest ancestor with a declared of implied "char" value (<a href="entrytbl">entrytbl</a>, if any, or 
    <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>charoff</b> <i>(optional)</i>: 
      
    The pertcentage of the column width to the left of the char 
    used in the align attribute.  
    Default is implied from the nearest ancestor with a declared of implied "charoff" value (<a href="entrytbl">entrytbl</a>, if any, or 
    <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
      The <code class="codeline">colspec</code> tag is an empty tag and 
      does not contain any children.
        </div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="tgroup">tgroup</a>, <a href="thead">thead</a>, <a href="tfoot">tfoot</a>, <a href="entrytbl">entrytbl</a>
</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;spanspec&gt; tag                                                          

</h1></div>
  The <code class="codeline">spanspec</code> tag identifies a horizontal 
  span of columns and associated attributes that can subsequently 
  be referenced by its spanname for repeated use in 
        <a href="entry">entry</a> or <a href="entrytbl">entrytbl</a> in different 
        <a href="row">row</a>s.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="myers_briggs" summary="Chart of 
    Myers-Briggs types, with each column representing 
    opposite ends of the four dichotomies."&gt;
  &lt;tgroup cols="2" align="center"&gt;
    &lt;colspec colname="col1" colnum="1" /&gt;
    &lt;colspec colname="col2" colnum="2" /&gt;
    &lt;spanspec namest="col1" nameend="col2"                                                          

spanname="dich" /&gt;
    &lt;thead&gt;
      &lt;row&gt;
        &lt;entry spanname="dich"&gt;                                                          

Dichotomies
        &lt;/entry&gt;
      &lt;/row&gt;
    &lt;/thead&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry&gt;Extroverted&lt;/entry&gt;
        &lt;entry&gt;Introverted&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Sensing&lt;/entry&gt;
        &lt;entry&gt;iNtuition&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Thinking&lt;/entry&gt;
        &lt;entry&gt;Feeling&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Judging&lt;/entry&gt;
        &lt;entry&gt;Perceiving&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="table" id="myers_briggs"><table cellspacing="0" cellpadding="0" align="center" summary="Chart of Myers-Briggs types, with each column representing opposite ends of the four dichotomies." style="border: 1px solid ;">
<caption align="bottom" class="table-text"><span class="cnx_label">Table 1</span></caption>
<thead valign="bottom">                                                          

<tr>                                                          

<th colspan="2" style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">                                                          

Dichotomies                                                          

</th>                                                          

</tr>                                                          

</thead>
<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Extroverted</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">Introverted</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Sensing</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">iNtuition</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Thinking</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">Feeling</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: center ! important;">Judging</td>                                                          

<td style="border: 0 none  ! important; text-align: center ! important;">Perceiving</td>                                                          

</tr>                                                          

</tbody>
</table></div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>namest</b> <i>(required)</i>: 
      
    Name of the furthest left column in the span. Must correspond to the value of a "colname" attribute in a <a href="colspec">colspec</a>.
        </li>
<li class="item">
<b>nameend</b> <i>(required)</i>: 
      
    Name of the furthest right column in the span. Must correspond to the value of a "colname" attribute in a <a href="colspec">colspec</a>.
        </li>
<li class="item">
<b>spanname</b> <i>(required)</i>: 
      
    Name for the horizontal span (for reference by <a href="entry">entry</a> and                                                           

<a href="entrytbl">entrytbl</a>).
        </li>
<li class="item">
<b>colsep</b> <i>(optional)</i>: 
      
    Sets whether the internal column rulings are displayed or not (ignored for the rightmost column of a <a href="table">table</a>, where the 
    "frame" value applies, and for the rightmost column of an <a href="entrytbl">entrytbl</a>, where the <a href="entrytbl">entrytbl</a>'s 
    "colsep" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display column rulings.</li>                                                          
<li class="item">any other integer - Display column rulings.</li>                                                          

</ul></div>
    Default is implied from the <a href="colspec">colspec</a> of the column specified by the "namest" attribute.
        </li>
<li class="item">
<b>rowsep</b> <i>(optional)</i>: 
      
    Sets whether the internal row rulings are displayed or not (ignored for the last <a href="row">row</a> of the <a href="table">table</a>, where 
    the "frame" value applies, and for the last <a href="row">row</a> of an <a href="entrytbl">entrytbl</a>, where the <a href="entrytbl">entrytbl</a>'s 
    "rowsep" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display row rulings.</li>                                                          
<li class="item">any other integer - Display row rulings.</li>                                                          

</ul></div>
    Default is implied from the <a href="colspec">colspec</a> of the column specified by the "namest" attribute.
        </li>
<li class="item">
<b>align</b> <i>(optional)</i>: 
      
    Sets how the text will be aligned.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">left - Left aligned.</li>                                                          
<li class="item">right - Right aligned.</li>                                                          
<li class="item">center - Center aligned (default).</li>                                                          
<li class="item">justify - Right and left aligned.</li>                                                          
<li class="item">char - Aligns to the leftmost occurrence of the value of the char attribute.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>char</b> <i>(optional)</i>: 
      
    The character used in the align attribute.  
    Default is implied from the <a href="colspec">colspec</a> of the column specified by the "namest" attribute.
        </li>
<li class="item">
<b>charoff</b> <i>(optional)</i>: 
      
    The pertcentage of the column width to the left of the char 
    used in the align attribute.  
    Default is implied from the <a href="colspec">colspec</a> of the column specified by the "namest" attribute.
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
      The <code class="codeline">spanspec</code> tag is an empty tag and 
      does not contain any children.
        </div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="tgroup">tgroup</a>, <a href="entrytbl">entrytbl</a>
</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;thead&gt; tag                                                          

</h1></div>
  The <code class="codeline">thead</code> tag identifies the heading 
        <a href="row">row</a> of a <a href="tgroup">tgroup</a> or 
        <a href="entrytbl">entrytbl</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="tictactoe" summary="A 3 by 3 table 
    representing a completed game of tic tac toe 
    in which neither player has won."&gt;
  &lt;tgroup cols="3" align="center"&gt;
    &lt;colspec colnum="1" colname="c1"/&gt;
    &lt;colspec colnum="2" colname="c2"/&gt;
    &lt;colspec colnum="3" colname="c3"/&gt;
    &lt;thead&gt;
      &lt;row&gt;
        &lt;entry namest="c1" nameend="c3"&gt;                                                          

A game of tic-tac-toe
        &lt;/entry&gt;
      &lt;/row&gt;
    &lt;/thead&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="tictactoe" class="table">                                                          

<table style="border: 1px solid ;" summary="A 3 by 3 table representing a completed game of tic tac toe in which neither player has won." align="center" cellpadding="0" cellspacing="0">                                                          

<caption class="table-text" align="bottom">                                                          

<span class="cnx_label">Table 1</span>                                                          

</caption>                                                          

<thead valign="bottom">                                                          

<tr>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;" colspan="3">                                                            

A game of tic-tac-toe                                                          

</th>                                                          

</tr>                                                          

</thead>                                                          

<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">x</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">x</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">x</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">o</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: center ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: center ! important;">x</td>                                                          

<td style="border: 0 none  ! important; text-align: center ! important;">o</td>                                                          

</tr>                                                          

</tbody>                                                          

</table>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>valign</b> <i>(optional)</i>: 
                                                                

Vertical position of the text within the <a href="entry">entry</a>.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">top</li>                                                          
<li class="item">middle</li>                                                          
<li class="item">bottom - (default)</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="colspec">colspec</a> (zero or more), <a href="row">row</a> (one or more)</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="tgroup">tgroup</a>, <a href="entrytbl">entrytbl</a>
</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;tfoot&gt; tag                                                          

</h1></div>
  The <code class="codeline">tfoot</code> tag identifies the 
        <a href="row">row</a>s of footer information that are displayed after 
  the <a href="tbody">tbody</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="tictactoe" summary="A 3 by 3 table 
    representing a completed game of tic tac toe 
    in which neither player has won."&gt;
  &lt;tgroup cols="3" align="center"&gt;
    &lt;colspec colnum="1" colname="c1"/&gt;
    &lt;colspec colnum="2" colname="c2"/&gt;
    &lt;colspec colnum="3" colname="c3"/&gt;
    &lt;tfoot&gt;
      &lt;row&gt;
        &lt;entry namest="c1" nameend="c3"&gt;                                                          

A game of tic-tac-toe
        &lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tfoot&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="tictactoe" class="table">                                                          

<table style="border: 1px solid ;" summary="A 3 by 3 table representing a completed game of tic tac toe in which neither player has won." align="center" cellpadding="0" cellspacing="0">                                                          

<caption class="table-text" align="bottom">                                                          

<span class="cnx_label">Table 1</span>                                                          

</caption>                                                          

<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">x</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">x</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">x</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">o</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">x</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">o</td>                                                          

</tr>                                                          

</tbody>                                                          

<tfoot valign="top">                                                          

<tr>                                                          

<th style="border: 0 none  ! important; text-align: center ! important;" colspan="3">                                                            

A game of tic-tac-toe                                                          

</th>                                                          

</tr>                                                          

</tfoot>                                                          

</table>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>valign</b> <i>(optional)</i>: 
                                                                

Vertical position of the text within the <a href="entry">entry</a>.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">top - (default)</li>                                                          
<li class="item">middle</li>                                                          
<li class="item">bottom</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="colspec">colspec</a> (zero or more), <a href="row">row</a> (one or more)</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="tgroup">tgroup</a>, <a href="entrytbl">entrytbl</a>
</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;tbody&gt; tag                                                          

</h1></div>
  The <code class="codeline">tbody</code> tag identifies the body of a 
        <a href="tgroup">tgroup</a> or <a href="entrytbl">entrytbl</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="tictactoe" summary="A 3 by 3 table 
    representing a completed game of tic tac toe 
    in which neither player has won."&gt;
  &lt;title&gt;A game of tic-tac-toe&lt;/title&gt;
  &lt;tgroup cols="3"&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;o&lt;/entry&gt;
        &lt;entry&gt;x&lt;/entry&gt;
        &lt;entry&gt;o&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="tictactoe" class="table">                                                          

<table style="border: 1px solid ;" summary="A 3 by 3 table representing a completed game of tic tac toe in which neither player has won." align="center" cellpadding="0" cellspacing="0">                                                          

<caption class="table-text" align="bottom">                                                          

<span class="cnx_label">Table 1: </span>                                                          

<strong class="title">A game of tic-tac-toe</strong>                                                          

</caption>                                                          

<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">x</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">x</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">x</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">o</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: left ! important;">o</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: left ! important;">x</td>                                                          

<td style="border: 0 none  ! important; text-align: left ! important;">o</td>                                                          

</tr>                                                          

</tbody>                                                          

</table>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>valign</b> <i>(optional)</i>: 
                                                                

Vertical position of the text within the <a href="entry">entry</a>.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">top - (default)</li>                                                          
<li class="item">middle</li>                                                          
<li class="item">bottom</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="row">row</a> (one or more)</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="tgroup">tgroup</a>, <a href="entrytbl">entrytbl</a>
</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;row&gt; tag                                                          

</h1></div>
  The <code class="codeline">row</code> tag identifies the row of 
  information in a <a href="thead">thead</a>, <a href="tbody">tbody</a>, or 
        <a href="tfoot">tfoot</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="myers_briggs" summary="Chart of 
    Myers-Briggs types, with each column representing 
    opposite ends of the four dichotomies."&gt;
  &lt;tgroup cols="2" align="center"&gt;
    &lt;colspec colname="col1" colnum="1" /&gt;
    &lt;colspec colname="col2" colnum="2" /&gt;
    &lt;thead&gt;
      &lt;row&gt;
        &lt;entry namest="col1" nameend="col2"&gt;                                                          

Dichotomies
        &lt;/entry&gt;
      &lt;/row&gt;
    &lt;/thead&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry&gt;Extroverted&lt;/entry&gt;
        &lt;entry&gt;Introverted&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Sensing&lt;/entry&gt;
        &lt;entry&gt;iNtuition&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Thinking&lt;/entry&gt;
        &lt;entry&gt;Feeling&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;Judging&lt;/entry&gt;
        &lt;entry&gt;Perceiving&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="table" id="myers_briggs"><table cellspacing="0" cellpadding="0" align="center" summary="Chart of Myers-Briggs types, with each column representing opposite ends of the four dichotomies." style="border: 1px solid ;">
<caption align="bottom" class="table-text"><span class="cnx_label">Table 1</span></caption>
<thead valign="bottom">                                                          

<tr>                                                          

<th colspan="2" style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">                                                          

Dichotomies                                                          

</th>                                                          

</tr>                                                          

</thead>
<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Extroverted</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">Introverted</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Sensing</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">iNtuition</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: center ! important;">Thinking</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: center ! important;">Feeling</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: center ! important;">Judging</td>                                                          

<td style="border: 0 none  ! important; text-align: center ! important;">Perceiving</td>                                                          

</tr>                                                          

</tbody>
</table></div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>valign</b> <i>(optional)</i>: 
                                                                

Vertical position of the text within the <a href="entry">entry</a>.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">top</li>                                                          
<li class="item">middle</li>                                                          
<li class="item">bottom</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or default "valign" value (<a href="thead">thead</a>, <a href="tfoot">tfoot</a>, 
    <a href="tbody">tbody</a>).
        </li>
<li class="item">
<b>rowsep</b> <i>(optional)</i>: 
      
    Sets whether the internal row rulings are displayed or not (ignored for the last <a href="row">row</a> of the <a href="table">table</a>, where 
    the "frame" value applies, and for the last <a href="row">row</a> of an <a href="entrytbl">entrytbl</a>, where the <a href="entrytbl">entrytbl</a>'s 
    "rowsep" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display row rulings.</li>                                                          
<li class="item">any other integer - Display row rulings.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "rowsep" value (<a href="entrytbl">entrytbl</a> or <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="entry">entry</a> (one or more), <a href="entrytbl">entrytbl</a> (one or more)</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="thead">thead</a>, <a href="tfoot">tfoot</a>, <a href="tbody">tbody</a>
</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;entrytbl&gt; tag                                                          

</h1></div>
  The <code class="codeline">entrytbl</code> tag takes the place of an 
        <a href="entry">entry</a>, but fits into a single <a href="row">row</a> of 
        <a href="tbody">tbody</a> in a tgroup. The content model is the same as 
  that of a <a href="tgroup">tgroup</a> except that <a href="tfoot">tfoot</a> is 
  ommitted and <code class="codeline">entrytbl</code> is self-excluding.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="periodic_table"
       summary="A few elements and
       their atomic properties."&gt;
  &lt;tgroup cols="2"&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entrytbl cols="2"&gt;                                                          

&lt;colspec colnum="1" colname="hyd1"/&gt;                                                          

&lt;colspec colnum="2" colname="hyd2"/&gt;                                                          

&lt;thead&gt;                                                          

&lt;row&gt;                                                          

&lt;entry namest="hyd1" nameend="hyd2"&gt;                                                          

Hydrogen                                                          

&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;/thead&gt;                                                          

&lt;tbody&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Atomic Number:&lt;/entry&gt;                                                          

&lt;entry&gt;1&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Atomic Symbol:&lt;/entry&gt;                                                          

&lt;entry&gt;H&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Atomic Weight:&lt;/entry&gt;                                                          

&lt;entry&gt;1.0079&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Atomic Radius:&lt;/entry&gt;                                                          

&lt;entry&gt;78 pm&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Melting Point:&lt;/entry&gt;                                                          

&lt;entry&gt;-259.34 C&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Boiling Point:&lt;/entry&gt;                                                          

&lt;entry&gt;-252.87 C&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;/tbody&gt;
        &lt;/entrytbl&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entrytbl cols="2"&gt;                                                          

&lt;colspec colnum="1" colname="lit1"/&gt;                                                          

&lt;colspec colnum="2" colname="lit2"/&gt;                                                          

&lt;thead&gt;                                                          

&lt;row&gt;                                                          

&lt;entry namest="lit1" nameend="lit2"&gt;                                                          

Lithium                                                          

&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;/thead&gt;                                                          

&lt;tbody&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Atomic Number:&lt;/entry&gt;                                                          

&lt;entry&gt;3&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Atomic Symbol:&lt;/entry&gt;                                                          

&lt;entry&gt;Li&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Atomic Weight:&lt;/entry&gt;                                                          

&lt;entry&gt;6.941&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Atomic Radius:&lt;/entry&gt;                                                          

&lt;entry&gt;152 pm&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Melting Point:&lt;/entry&gt;                                                          

&lt;entry&gt;108.5 C&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;row&gt;                                                          

&lt;entry&gt;Boiling Point:&lt;/entry&gt;                                                          

&lt;entry&gt;1342 C&lt;/entry&gt;                                                          

&lt;/row&gt;                                                          

&lt;/tbody&gt;
        &lt;/entrytbl&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="table" id="periodic_table"><table cellspacing="0" cellpadding="0" align="center" summary="A few elements and their atomic properties." style="border: 1px solid ;">
<caption align="bottom" class="table-text"><span class="cnx_label">Table 1</span></caption>
<tbody valign="top">                                                          

<tr>                                                          

<td class="entrytbl" style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; padding: 0 ! important; height: 100%;"><table width="100%" cellspacing="0" cellpadding="0" style="border: 0 none  ! important; margin: 0 ! important; height: 100%;">                                                            

  <thead valign="bottom">                                                            

    <tr>                                                            

      <th colspan="2" style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">
    Hydrogen                                                            

      </th>                                                            

    </tr>                                                            

  </thead>                                                            

  <tbody valign="top">                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Atomic Number:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">1</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Atomic Symbol:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">H</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Atomic Weight:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">1.0079</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Atomic Radius:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">78 pm</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Melting Point:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">-259.34 C</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: left ! important;">Boiling Point:</td>                                                            

      <td style="border: 0 none  ! important; text-align: left ! important;">-252.87 C</td>                                                            

    </tr>                                                            

  </tbody>                                                            

</table></td>                                                          

</tr>                                                          

<tr>                                                          

<td class="entrytbl" style="border: 0 none  ! important; padding: 0 ! important; height: 100%;"><table width="100%" cellspacing="0" cellpadding="0" style="border: 0 none  ! important; margin: 0 ! important; height: 100%;">                                                            

  <thead valign="bottom">                                                            

    <tr>                                                            

      <th colspan="2" style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">
    Lithium                                                            

      </th>                                                            

    </tr>                                                            

  </thead>                                                            

  <tbody valign="top">                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Atomic Number:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">3</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Atomic Symbol:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">Li</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Atomic Weight:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">6.941</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Atomic Radius:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">152 pm</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Melting Point:</td>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">108.5 C</td>                                                            

    </tr>                                                            

    <tr>                                                            

      <td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: left ! important;">Boiling Point:</td>                                                            

      <td style="border: 0 none  ! important; text-align: left ! important;">1342 C</td>                                                            

    </tr>                                                            

  </tbody>                                                            

</table></td>                                                          

</tr>                                                          

</tbody>
</table></div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>cols</b> <i>(required)</i>: 
      
    Number of columns in the <a href="entrytbl">entrytbl</a>.  Must be a positive integer.
        </li>
<li class="item">
<b>colname</b> <i>(optional)</i>: 
      
    Name referring to the "colname" attribute in the corresponding <a href="colspec">colspec</a> for the <code class="codeline">entrytbl</code>'s 
    column.
        </li>
<li class="item">
<b>spanname</b> <i>(optional)</i>: 
      
    Name of horizontal spanning of columns.  Must correspond to the value of a "spanname" attribute in a <a href="spanspec">spanspec</a> of the 
    ancestor <a href="tgroup">tgroup</a>.
        </li>
<li class="item">
<b>namest</b> <i>(optional)</i>: 
      
    Name of the furthest left column in a horizontal spanning of columns.  Must correspond to the value of a "colname" attribute in a 
    <a href="colspec">colspec</a> of the ancestor <a href="tgroup">tgroup</a>.
        </li>
<li class="item">
<b>nameend</b> <i>(optional)</i>: 
      
    Name of the furthest right column in a horizontal spanning of columns.  Must correspond to the value of a "colname" attribute in a 
    <a href="colspec">colspec</a> of the ancestor <a href="tgroup">tgroup</a>.
        </li>
<li class="item">
<b>colsep</b> <i>(optional)</i>: 
      
    Sets whether the internal column rulings are displayed or not (ignored for the rightmost column of the <a href="table">table</a>, where 
    the "frame" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display column rulings.</li>                                                          
<li class="item">any other integer - Display column rulings.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "colsep" value (<a href="spanspec">spanspec</a> specified by the 
    "spanname" attribute, <a href="colspec">colspec</a>, or <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>rowsep</b> <i>(optional)</i>: 
      
    Sets whether the internal row rulings are displayed or not (ignored for the last <a href="row">row</a> of the table, where the "frame" 
    value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display row rulings.</li>                                                          
<li class="item">any other integer - Display row rulings.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "rowsep" value (<a href="row">row</a>, <a href="spanspec">spanspec</a> 
    specified by the "spanname" attribute, <a href="colspec">colspec</a>, or <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>align</b> <i>(optional)</i>: 
      
    Sets how the text will be aligned.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">left - Left aligned.</li>                                                          
<li class="item">right - Right aligned.</li>                                                          
<li class="item">center - Center aligned.</li>                                                          
<li class="item">justify - Right and left aligned.</li>                                                          
<li class="item">char - Aligns to the leftmost occurrence of the value of the char attribute.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "align" value (<a href="spanspec">spanspec</a> specified by the 
    "spanname" attribute, <a href="colspec">colspec</a>, or <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>char</b> <i>(optional)</i>: 
      
    The character used in the align attribute.  
    Default is implied from the nearest ancestor with a declared or implied "char" value (<a href="spanspec">spanspec</a> specified by the 
    "spanname" attribute, <a href="colspec">colspec</a>, or <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>charoff</b> <i>(optional)</i>: 
      
    The pertcentage of the column width to the left of the char 
    used in the align attribute.  
    Default is implied from the nearest ancestor with a declared or implied "charoff" value (<a href="spanspec">spanspec</a> specified by the 
    "spanname" attribute, <a href="colspec">colspec</a>, or <a href="tgroup">tgroup</a>).
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="colspec">colspec</a> (zero or more), <a href="spanspec">spanspec</a> (zero or more), <a href="thead">thead</a> (zero or one), <a href="tbody">tbody</a> (one)</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="row">row</a></div>

<div id="entry"><h1 >Using the                                                           

&lt;entry&gt; tag                                                          

</h1></div>
  The <code class="codeline">entry</code> tag identifies a table cell in a 
        <a href="row" >row</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;table id="report_card" summary="The first column 
    lists each course. Each row in the second column 
    delineates a semester. The corresponding row in
    the third column shows that semester's grade.  
    The footer tallies the student's average."&gt;
  &lt;title&gt;Report card&lt;/title&gt;
  &lt;tgroup cols="3"&gt;
    &lt;colspec colnum="1" colname="c1" /&gt;
    &lt;colspec colnum="2" colname="c2" /&gt;
    &lt;colspec colnum="3" colname="c3" /&gt;
    &lt;thead&gt;
      &lt;row&gt;
        &lt;entry&gt;Course&lt;/entry&gt;
        &lt;entry&gt;Semester&lt;/entry&gt;
        &lt;entry&gt;Grade&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/thead&gt;
    &lt;tfoot&gt;
      &lt;row&gt;
        &lt;entry namest="c1" nameend="c2"&gt;                                                          

Average:
        &lt;/entry&gt;
        &lt;entry&gt;85.5%&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tfoot&gt;
    &lt;tbody&gt;
      &lt;row&gt;
        &lt;entry morerows="1"&gt;Biology&lt;/entry&gt;
        &lt;entry&gt;1&lt;/entry&gt;
        &lt;entry&gt;86%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;2&lt;/entry&gt;
        &lt;entry&gt;91%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry morerows="1"&gt;English&lt;/entry&gt;
        &lt;entry&gt;1&lt;/entry&gt;
        &lt;entry&gt;87%&lt;/entry&gt;
      &lt;/row&gt;
      &lt;row&gt;
        &lt;entry&gt;2&lt;/entry&gt;
        &lt;entry&gt;78%&lt;/entry&gt;
      &lt;/row&gt;
    &lt;/tbody&gt;
  &lt;/tgroup&gt;
&lt;/table&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="report_card" class="table">                                                          

<table style="border: 1px solid ;" summary="The first column lists each course. Each row in the second column delineates a semester. The corresponding row in the third column shows that semester's grade.  The footer tallies the student's average." align="center" cellpadding="0" cellspacing="0">                                                          

<caption class="table-text" align="bottom">                                                          

<span class="cnx_label">Table 1: </span>                                                          

<strong class="title">Report card</strong>                                                          

</caption>                                                          

<thead valign="bottom">                                                          

<tr>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Course</th>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">Semester</th>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">Grade</th>                                                          

</tr>                                                          

</thead>                                                          

<tbody valign="top">                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;" rowspan="2">Biology</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">1</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">86%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">2</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">91%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;" rowspan="2">English</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">1</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">87%</td>                                                          

</tr>                                                          

<tr>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 1px solid; text-align: left ! important;">2</td>                                                          

<td style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 0 none ! important; border-bottom: 1px solid; text-align: left ! important;">78%</td>                                                          

</tr>                                                          

</tbody>                                                          

<tfoot valign="top">                                                          

<tr>                                                          

<th style="border-top: 0 none ! important; border-left: 0 none ! important; border-right: 1px solid; border-bottom: 0 none ! important; text-align: left ! important;" colspan="2">                                                            

Average:                                                          

</th>                                                          

<th style="border: 0 none  ! important; text-align: left ! important;">85.5%</th>                                                          

</tr>                                                          

</tfoot>                                                          

</table>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>morerows</b> <i>(optional)</i>: 
                                                                

How many more rows the <code class="codeline">entry</code> will span vertically.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 -                                                           

The <code class="codeline">entry</code> will span no rows (default).                                                          

</li>                                                          
<li class="item">a positive integer -                                                           

The number of rows in the span after the current one.                                                          

</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>colname</b> <i>(optional)</i>: 
      
    Name referring to the "colname" attribute in the corresponding <a href="colspec" >colspec</a> for the <code class="codeline">entry</code>'s column.
        </li>
<li class="item">
<b>spanname</b> <i>(optional)</i>: 
      
    Name of horizontal spanning of columns.  Must correspond to the value of a "spanname" attribute in the <a href="spanspec" >spanspec</a> of an 
    ancestor <a href="entrytbl" >entrytbl</a> or <a href="tgroup" >tgroup</a>.
        </li>
<li class="item">
<b>namest</b> <i>(optional)</i>: 
      
    Name of the furthest left column in a horizontal spanning of columns.  Must correspond to the value of a "colname" attribute in 
    the <a href="colspec" >colspec</a> of an ancestor <a href="entrytbl" >entrytbl</a> or <a href="tgroup" >tgroup</a>.
        </li>
<li class="item">
<b>nameend</b> <i>(optional)</i>: 
      
    Name of the furthest right column in a horizontal spanning of columns.  Must correspond to the value of a "colname" attribute in 
    the <a href="colspec" >colspec</a> of an ancestor <a href="entrytbl" >entrytbl</a> or <a href="tgroup" >tgroup</a>.
        </li>
<li class="item">
<b>colsep</b> <i>(optional)</i>: 
      
    Sets whether the internal column rulings are displayed or not (ignored for the rightmost column of a <a href="table" >table</a>, where the 
    "frame" value applies, and for the rightmost column of an <a href="entrytbl" >entrytbl</a>, where the <a href="entrytbl" >entrytbl</a>'s 
    "colsep" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display column rulings.</li>                                                          
<li class="item">any positive integer - Display column rulings.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "colsep" value (<a href="spanspec" >spanspec</a> specified by the 
    "spanname" attribute, <a href="colspec" >colspec</a>, <a href="entrytbl" >entrytbl</a>, or <a href="tgroup" >tgroup</a>).
        </li>
<li class="item">
<b>rowsep</b> <i>(optional)</i>: 
      
    Sets whether the internal row rulings are displayed or not (ignored for the last <a href="row" >row</a> of the <a href="table" >table</a>, where 
    the "frame" value applies, and for the last <a href="row" >row</a> of an <a href="entrytbl" >entrytbl</a>, where the <a href="entrytbl" >entrytbl</a>'s 
    "rowsep" value applies).                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">0 - Do not display row rulings.</li>                                                          
<li class="item">any positive integer - Display row rulings.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "rowsep" value (<a href="row" >row</a>, <a href="spanspec" >spanspec</a> 
    specified by the "spanname" attribute, <a href="colspec" >colspec</a>, <a href="entrytbl" >entrytbl</a>, or <a href="tgroup" >tgroup</a>).
        </li>
<li class="item">
<b>align</b> <i>(optional)</i>: 
      
    Sets how the text will be aligned.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">left - Left aligned.</li>                                                          
<li class="item">right - Right aligned.</li>                                                          
<li class="item">center - Center aligned.</li>                                                          
<li class="item">justify - Right and left aligned.</li>                                                          
<li class="item">char - Aligns to the leftmost occurrence of the value of the char attribute.</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "align" value (<a href="spanspec" >spanspec</a> specified by the 
    "spanname" attribute, <a href="colspec" >colspec</a>, <a href="entrytbl" >entrytbl</a>, or <a href="tgroup" >tgroup</a>).
        </li>
<li class="item">
<b>char</b> <i>(optional)</i>: 
      
    The character used in the align attribute.  
    Default is implied from the nearest ancestor with a declared or implied "char" value (<a href="spanspec" >spanspec</a> specified by the 
    "spanname" attribute, <a href="colspec" >colspec</a>, <a href="entrytbl" >entrytbl</a>, or <a href="tgroup" >tgroup</a>).
        </li>
<li class="item">
<b>charoff</b> <i>(optional)</i>: 
      
    The pertcentage of the column width to the left of the char 
    used in the align attribute.  
    Default is implied from the nearest ancestor with a declared or implied "charoff" value (<a href="spanspec" >spanspec</a> specified by the 
    "spanname" attribute, <a href="colspec" >colspec</a>, <a href="entrytbl" >entrytbl</a>, or <a href="tgroup" >tgroup</a>).
        </li>
<li class="item">
<b>valign</b> <i>(optional)</i>: 
                                                                

Vertical position of the text within the <a href="entry" >entry</a>.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">top</li>                                                          
<li class="item">middle</li>                                                          
<li class="item">bottom</li>                                                          

</ul></div>
    Default is implied from the nearest ancestor with a declared or implied "valign" value (<a href="row" >row</a>).
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="para">para</a>, <a href="term">term</a>, <a href="cite-title">cite-title</a>, <a href="cite">cite</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="media">media</a>, <a href="footnote">footnote</a>, <a href="link">link</a>, <a href="newline">newline</a>, <a href="space">space</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="row">row</a></div>

<div id="rule"><h1 >Using the                                                           

&lt;rule&gt; tag                                                          

</h1></div>
  The <code class="codeline">rule</code> tag defines any type of "rule," 
  such as a theorem, axiom, lemma, rule of thumb, etc., that 
  is presented as a statement optionally accompanied by a proof or  
  examples. This tag is especially useful for mathematical texts.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;rule type='theorem' id='pythag-rule'&gt;
  &lt;title&gt;Pythagorean Theorem&lt;/title&gt;
  &lt;statement id='pythag-statement'&gt;
    &lt;para id='pythag-para1'&gt;
      On a right triangle, the sum of the squares of 
      the sides equals the square of the hypotenuse.
    &lt;/para&gt;
  &lt;/statement&gt;
  &lt;proof id='pythag-proof'&gt;
    &lt;para id='pythag-para2'&gt;
      Your favorite proof goes here.
    &lt;/para&gt;
  &lt;/proof&gt;
  &lt;example id="pythag-example"&gt;
    &lt;para id='pythag-para3'&gt;
      Take a right triangle whose sides are of length 
      3, 4, and 5. In this case the sum of the square 
      of the two shorter sides is 9+16=25. The square 
      of the hypotenuse is 25. So the theorem holds.
    &lt;/para&gt;
  &lt;/example&gt;
&lt;/rule&gt; 
        </code></pre></div>
        <p class="para">Results in this display:</p>
         <div class="rule" id="pythag-rule">
<h2 class="rule-header">
<span class="cnx_label">Theorem 1: </span><strong class="title">Pythagorean Theorem</strong>
</h2>
<div class="statement" id="pythag-statement"><p class="para" id="pythag-para1">
      On a right triangle, the sum of the 
      squares of the sides equals the square 
      of the hypotenuse.
    </p></div>
<div class="proof" id="pythag-proof">
<h3 class="proof-header"><span class="cnx_label">Proof</span></h3>
<p class="para" id="pythag-para2">
      Your favorite proof goes here.
    </p>
</div>
<div class="example" id="pythag-example">
<h3 class="example-header"><span class="cnx_label">Example</span></h3>
<p class="para" id="pythag-para3">
      Take a right triangle whose sides are 
      of length 3, 4, and 5. In this case 
      the sum of the square of the two 
      shorter sides is 9+16=25. The square 
      of the hypotenuse is 25. So the 
      theorem holds.
    </p>
</div>
</div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of rule in order to give specialized control over numbering.                                                          

Rules of the same type are numbered in series (i.e., Rule 1, Rule 2...).                                                          

Type can be any user-defined value, but specially supported values                                                           

("rule", "theorem", "lemma", "corollary", "law", and "proposition") will                                                          

auto-generate a label corresponding to that type.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">First, <code class="codeline">rule</code> may contain an optional <a href="#label">label</a> tag.
        Next, it may contain an optional <a href="#title">title</a> tag. Next, it must contain one or
        more <a href="#statement">statement</a> tags. Finally, <code class="codeline">rule</code> may contain zero
        or more <a href="#proof">proof</a> tags and zero or more <a href="#example">example</a> tags in any order.</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>
</div>

<div id="statement"><h1 >Using the                                                           

&lt;statement&gt; tag                                                          

</h1></div>
  The <code class="codeline">statement</code> tag is used inside the 
        <a href="rule" >rule</a> tag to write a definition or description of 
  the rule in which it is placed.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;rule type='theorem' id='pythag-rule'&gt;
  &lt;title&gt;Pythagorean Theorem&lt;/title&gt;
  &lt;statement id='pythag-statement'&gt;
    &lt;para id='pythag-para1'&gt;
      On a right triangle, the sum of the squares of 
      the sides equals the square of the hypotenuse.
    &lt;/para&gt;
  &lt;/statement&gt;
&lt;/rule&gt; 
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="rule" id="pythag-rule">
<h3 class="rule-header">                                                          

<span class="cnx_label">Theorem 1: </span>                                                          

<strong class="title">Pythagorean Theorem</strong>
</h3>                                                          

<div class="statement" id="pythag-statement"><p class="para" id="pythag-para1">
      On a right triangle, the sum of the 
      squares of the sides equals the square 
      of the hypotenuse.                                                          

</p></div>
</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of statement.                                                          

Type can be any user-defined value that reflects the purpose of the statement.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="label">label</a> (one, optional), <a href="title">title</a> (one, optional), <a href="section">section</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="media">media</a>, <a href="list">list</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, <a href="para">para</a>
</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="rule">rule</a></div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;proof&gt; tag                                                          

</h1></div>
  The <code class="codeline">proof</code> tag is used to present the 
  proof or explanation of a <a href="rule" >rule</a>.  The 
        <a href="statement" >statement</a> and <code class="codeline">proof</code> tags 
  appear inside the <a href="rule" >rule</a> tag to state a rule and to 
  present the proof of the rule.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;rule id="py-rule" type="theorem"&gt;
  &lt;title&gt;Pythagorean Theorem&lt;/title&gt;
  &lt;statement id="py-statement"&gt;
    &lt;para id="ruleexp1"&gt;
      On a right triangle, the sum of the squares of 
      the sides equals the square of the hypotenuse.
    &lt;/para&gt;
  &lt;/statement&gt;
  &lt;proof id="py-proof"&gt;
    &lt;para id="ruleexp2"&gt;
      &lt;link url="http://en.wikipedia.org                                                          

/wiki/Pythagorean_theorem#Proofs"                                                          

window="new"&gt;
        Click here to see a few proofs.
      &lt;/link&gt;
    &lt;/para&gt;
  &lt;/proof&gt;
&lt;/rule&gt; 
        </code></pre></div>
        <p class="para">Results in this display:</p>
<div class="rule" id="py-rule">
<h2 class="rule-header">
<span class="cnx_label">Theorem 1: </span><strong class="title">Pythagorean Theorem</strong>
</h2>
<div class="statement" id="py-statement"><p class="para" id="ruleexp1"> 
      On a right triangle, the sum of the 
      squares of the sides equals the square 
      of the hypotenuse.
    </p></div>
<div class="proof" id="py-proof">
<h3 class="proof-header"><span class="cnx_label">Proof</span></h3>
<p class="para" id="ruleexp2"> 
      <a target="_blank" class="link newwindow" href="http://en.wikipedia.org/wiki/Pythagorean_theorem#Proofs">Click here to see a few proofs.</a> 
    </p>
</div>
</div> 


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
      
        Defines the type of proof. Type can be any user-defined value
        that reflects the purpose of the proof.
      </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="label">label</a> (one, optional), <a href="title">title</a> (one, optional), <a href="section">section</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="media">media</a>, <a href="list">list</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, <a href="para">para</a>
</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents"><a href="rule">rule</a></div>

<div id="definition"><h1 >Using the                                                           

&lt;definition&gt; tag                                                          

</h1></div>
    The <code class="codeline">definition</code> tag is used to define a 
    word or a term.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>                                                          

<p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;definition id='quarter-def'&gt;
  &lt;term&gt;quarter&lt;/term&gt;
  &lt;meaning id="meaning-part"&gt;
    One fourth of something.
  &lt;/meaning&gt;
  &lt;example id='quarter-ex-1'&gt;
    &lt;para id='quarter-para-1'&gt;
      "He cut the pie into quarters and 
      gave all four people a piece."
    &lt;/para&gt;
  &lt;/example&gt;
  &lt;meaning id="meaning-money"&gt;
    25 cents; a quarter of a dollar.
  &lt;/meaning&gt;
  &lt;seealso&gt;
    &lt;term&gt;dollar&lt;/term&gt;
    &lt;term&gt;penny&lt;/term&gt;
  &lt;/seealso&gt;
&lt;/definition&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<dl class="definition" id="quarter-def">
<dt>
<span class="cnx_label">Definition 1: </span><dfn class="term">quarter</dfn>
</dt>
<dd>
<div class="meaning" id="meaning-part">
<span class="cnx_label">1. 
        </span>
    One fourth of something.
  </div>
<div class="example" id="quarter-ex-1">
<h3 class="example-header"><span class="cnx_label">Example</span></h3>
<p class="para" id="quarter-para-1">
      "He cut the pie into quarters and gave 
      all four people a piece."
    </p>
</div>
</dd>
<dd><div class="meaning" id="meaning-money">
<span class="cnx_label">2. 
        </span>
    25 cents; a quarter of a dollar.
  </div></dd>
<dd class="seealso">
<span class="cnx_label">See Also: </span><dfn class="term">dollar</dfn>, <dfn class="term">penny</dfn>
</dd>
</dl>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
      
        Defines the type of definition in order to give specialized control over numbering.                                                          

Definitions of the same type are numbered in series (i.e., Definition 1, Definition 2...).                                                          

Type can be used in conjunction with <a href="#label">label</a> so that definitions of each                                                          

user-defined type appear with their own label.  Type can be any user-defined value that                                                           

reflects the purpose of the definition.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
        First, <code class="codeline">definition</code> may contain an optional <a href="#label">label</a>
        tag. Next, it must contain a single <a href="#term">term</a> tag.  Then, it must contain
        one or more <a href="#meaning">meaning</a> tags, followed in turn by any optional 
        <a href="#example">example</a> tags associated with that meaning.  Finally,
        <code class="codeline">definition</code> may contain an optional <a href="#seealso">seealso</a> tag.
        </div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#glossary">glossary</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>
</div>

<div id="meaning"><h1 >Using the                                                           

&lt;meaning&gt; tag                                                          

</h1></div>
  The <code class="codeline">meaning</code> tag is used to give the 
  meaning of the <a href="term" >term</a> being defined in a 
        <a href="definition" >definition</a> tag. Each term can have multiple 
  definitions and therefore multiple 
        <code class="codeline">meaning</code> tags.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;definition id='quardef'&gt;
  &lt;term&gt;quarter&lt;/term&gt;
  &lt;meaning id="meaning-part"&gt;
    One fourth of something.
  &lt;/meaning&gt;
  &lt;example id='defex1'&gt;
    &lt;para id='parex1'&gt;
      "He cut the pie into quarters and 
      gave all four people a piece."
    &lt;/para&gt;
  &lt;/example&gt;
  &lt;meaning id="meaning-money"&gt;
    25 cents, a quarter of a dollar.
  &lt;/meaning&gt;
  &lt;seealso&gt;
    &lt;term&gt;dollar&lt;/term&gt;
    &lt;term&gt;penny&lt;/term&gt;
  &lt;/seealso&gt;
&lt;/definition&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<dl class="definition" id="quardef">
<dt>
<span class="cnx_label">Definition 1: </span><dfn class="term">quarter</dfn>
</dt>
<dd>
<div class="meaning" id="meaning-part">
<span class="cnx_label">1. 
        </span>
    One fourth of something.
  </div>
<div class="example" id="defex1">
<h2 class="example-header"><span class="cnx_label">Example</span></h2>
<p class="para" id="parex1">
      "He cut the pie into quarters and gave 
      all four people a piece."
    </p>
</div>
</dd>
<dd><div class="meaning" id="meaning-money">
<span class="cnx_label">2. 
        </span>
    25 cents, a quarter of a dollar.
  </div></dd>
<dd class="seealso">
<span class="cnx_label">See Also: </span><dfn class="term">dollar</dfn>, <dfn class="term">penny</dfn>
</dd>
</dl>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="title">title</a> (one, optional), <a href="para">para</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="media">media</a>, <a href="footnote">footnote</a>, <a href="link">link</a>, <a href="newline">newline</a>, <a href="space">space</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, <a href="term">term</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="definition">definition</a></div>

<div id="glossary"><h1 >Using the                                                           

&lt;glossary&gt; tag                                                          

</h1></div>
  The <code class="codeline">glossary</code> tag is used to insert 
  entries into a glossary that appears at the end of your CNXML 
  document. These entries are definitions of terms in your 
  document that you may not want to appear in the body of text. 
  For more information see <a href="http://cnx.org/content/m11215/latest/" target="_blank" class="link">CNXML Reference 
  Extensions</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;glossary id='module-glossary'&gt;
  &lt;definition id='quarter-def'&gt;
    &lt;term&gt;quarter&lt;/term&gt;
    &lt;meaning&gt;
      One fourth of something.
    &lt;/meaning&gt;
    &lt;example id='quarter-example'&gt;
      &lt;para id='glossary-para1'&gt;
        "He cut the pie into quarters and 
      gave all four people a piece."
      &lt;/para&gt;
    &lt;/example&gt;
  &lt;/definition&gt;
&lt;/glossary&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
 <div class="glossary-container" id="module-glossary">
<h2 class="glossary-header">Glossary</h2>
  <dl class="definition glossary" id="quarter-def">
<dt><dfn class="term">quarter:</dfn></dt>
<dd>
<div class="meaning" id="fs-id3823956">
      One fourth of something.
    </div>
<div class="example" id="quarter-example">
<h3 class="example-header"><span class="cnx_label">Example: </span></h3>
<p class="para" id="glossary-para1">
        "He cut the pie into quarters and 
      gave all four people a piece."
      </p>
</div>
</dd>
</dl>
</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="definition">definition</a> (one or more)</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">document</div>

<div id="seealso"><h1 >Using the                                                           

&lt;seealso&gt; tag                                                          

</h1></div>
  The <code class="codeline">seealso</code> tag is used to list related terms 
  that you believe are beneficial to the reader of the document.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>                                                          

<p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;definition id='quarter-def'&gt;
  &lt;term&gt;quarter&lt;/term&gt;
  &lt;meaning id="meaning-money"&gt;
    25 cents; a quarter of a dollar.
  &lt;/meaning&gt;
  &lt;seealso&gt;
    &lt;term&gt;dollar&lt;/term&gt;
    &lt;term&gt;penny&lt;/term&gt;
  &lt;/seealso&gt;
&lt;/definition&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<dl class="definition" id="quarter-def">
<dt>
<span class="cnx_label">Definition 1: </span><dfn class="term">quarter</dfn>
</dt>                                                          

<dd><div class="meaning" id="meaning-money">
    25 cents; a quarter of a dollar.
  </div></dd>
<dd class="seealso">
<span class="cnx_label">See Also: </span><dfn class="term">dollar</dfn>, <dfn class="term">penny</dfn>
</dd>
</dl>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

The type of "see also" item referenced.  Type can be any user-defined value                                                          

that reflects the purpose of the element.
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="label">label</a> (one, optional), <a href="term">term</a> (one or more)</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="definition">definition</a> (only one seealso tag may appear inside a definition tag)</div>

<div id="quote(block)"><h1 >Using the                                                           

&lt;quote&gt; tag                                                          

</h1></div>
  The <code class="codeline">quote</code> tag is used to insert a 
  quotation, either inline or set apart in a block.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="quoteexample"&gt;
  &lt;title&gt; To be or not to be...&lt;/title&gt;
  &lt;quote id="hamlet-quote"
         url='http://tinyurl.com/bu393'&gt; 
  "To be, or not to be: that is the question: 
  Whether 'tis nobler in the mind to suffer 
  The slings and arrows of outrageous fortune, 
  Or to take arms against a sea of troubles, 
  And by opposing end them?"&lt;/quote&gt;
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<h3 class="para-header">                                                          

<strong class="title"> To be or not to be...</strong>                                                          

</h3>                                                          

<div class="para" id="quoteexample">                                                          

<blockquote id="hamlet-quote" class="quote" cite="http://tinyurl.com/bu393">
  "To be, or not to be: that is the question: Whether 'tis nobler in the mind
  to suffer The slings and arrows of outrageous fortune, Or to take arms against
  a sea of troubles, And by opposing end them?"                                                          

<span class="quote-source">[<a class="link" href="http://tinyurl.com/bu393">source</a>]</span>                                                          

</blockquote>                                                          

</div>
        
  	  
<h2 class="example-header"><span class="cnx_label">Example</span></h2>
		<p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="famous-quote"&gt;
  One of Shakespeare's most famous quotes is
  &lt;quote display="inline"&gt;To be or not to be,
  that is the question.&lt;/quote&gt;
&lt;/para&gt;   
		</code></pre></div>
	    <p class="para">Results in this display:</p>
		<p class="para" id="famous-quote">One of Shakespeare's most famous quotes is <span class="quote inline">"To be or not to be, that is the question."</span></p>
		
    
<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">block - The quote will be set apart from the surrounding text (default).                                                          

If the display attribute is set to "block" or is absent, then an id is required.</li>                                                          
<li class="item">inline - The quote will be included in the                                                           

current line of text and will be surrounded by quotation marks.</li>                                                          
<li class="item">none - The quote will not be displayed.</li>                                                          

</ul></div>
        </li>
<li>
<i>Optional linking attributes (used to link to a quote's source):</i><div id="cnx_eip_help_linking_attributes_list" class="list"><ul class="bullet">
<li class="item">
<b>url</b> <i>(optional)</i>: 
      A Web path being linked to.  Verify that the location is stable and will not change.  You cannot use the "url" attribute in 
      combination with the "document", "target-id", "resource", or "version" attributes.
    </li>
<li class="item">
<b>document</b> <i>(optional)</i>: 
      The id of the module or collection being linked to (default is the present module).
    </li>
<li class="item">
<b>target-id</b> <i>(optional)</i>: 
      The id of an element in a module or collection, such as a section or an image (default is the root element of the target module 
      or collection).  Can refer to an element in the present module or, alternately, an element on a separate module if the 
      "document" attribute has been specified.  You cannot use the "target-id" attribute in combination with the "resource" attribute.
    </li>
<li class="item">
<b>resource</b> <i>(optional)</i>: 
      The name of a resource, such as a supplemental PDF or text document (default is nothing).  The resource must be a part of the 
      present module or, if the "document" attribute has been specified, must be part of the target module.
    </li>
<li class="item">
<b>version</b> <i>(optional)</i>: 
      The version of the module or collection being linked to (default is the latest version of the module or collection).  Can refer 
      to the module you are on or, alternately, a separate module or collection if the "document" attribute has been specified.
    </li>
<li class="item">
<b>window</b> <i>(optional)</i>: 
      <i>Possible values:</i>
<div class="list"><ul class="bullet">
<li class="item">replace - The code will navigate to the reference URL in the same current window (default).</li>
<li class="item">new - The code will be navigate to the reference URL in a new window</li>
</ul></div>
</li>
</ul></div>
</li>
<li class="item">
<b>type</b> <i>(optional)</i>: 
      
        The type of quote. Can be any user-defined value. You decide the value                                                           

of "type". The value should reflect the purpose of the quote. 
        </li>
<li class="item">
<b>id</b> <i>(optional for inline display quotes)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#para">para</a>, <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a> (block display only), <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a> (block display only), <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, <a href="#definition">definition</a>, <a href="#example">example</a>, <a href="#figure">figure</a>, <a href="#table">table</a>, <a href="#rule">rule</a>, <a href="#equation">equation</a>, <a href="#exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="figure"><h1 >Using the                                                           

&lt;figure&gt; tag                                                          

</h1></div>
  The <code class="codeline">figure</code> tag is used to provide the 
  structure for inserting a figure into a CNXML document. A figure 
  may contain an image, multimedia object, or caption tag.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;figure id="cute-dog"&gt;
  &lt;title&gt;The World's Cutest Dog&lt;/title&gt;
  &lt;media id="dogpic" alt="A dog sitting on a bed"&gt;
    &lt;image mime-type="image/jpeg" src="image1.jpg" /&gt;
  &lt;/media&gt;
  &lt;caption&gt;
     Notice how cute the dog is just sitting there.
  &lt;/caption&gt;
&lt;/figure&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="figure" id="cute-dog"><table border="0" cellpadding="0" cellspacing="0" align="center" width="50%">
<caption class="figure-caption" align="bottom">
<strong class="cnx_label">Figure 1: </strong>Notice how cute the dog is just sitting there.</caption>
<thead><tr><th class="figure-name"><strong class="title">The World's Cutest Dog</strong></th></tr></thead>
<tbody><tr><td class="inner-figure"><span class="media" id="dogpic"><img src="image1.jpg" alt="A dog sitting on a bed"></span></td></tr></tbody>
</table></div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>orient</b> <i>(optional)</i>: 
      
    Allows you to determine which way <a href="#subfigure">subfigure</a> elements are 
    arranged. Has no effect if the figure has no <a href="#subfigure">subfigure</a> children.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">horizontal - 
        Subfigures appear side by side (default).                                                          

</li>                                                          
<li class="item">vertical - 
        Subfigures appear one on top of the other.                                                          

</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of figure in order to give specialized control over numbering.                                                          

Figures of the same type are numbered in series (i.e., Figure 1, Figure 2...).                                                          

Type can be used in conjunction with <a href="#label">label</a> so that figures of each                                                          

user-defined type appear with their own label. Type can be any user-defined                                                           

value that reflects the purpose of the figure.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">                                                          

First, <code class="codeline">figure</code> may contain an optional                                                           

<a href="#label">label</a> tag, followed by an optional <a href="#title">title</a> tag.                                                          

Next, it must contain:                                                          

<ul>                                                          

<li> Two or more <a href="#subfigure">subfigure</a> tags, - OR - </li>                                                          
<li> One <a href="#media">media</a> tag, - OR -</li>                                                          
<li> One <a href="#table">table</a> tag, - OR - </li>                                                          
<li> One <a href="#code">code</a> tag.   </li>                                                          

</ul>

        Finally, <code class="codeline">figure</code> may contain an 
        optional <a href="#caption">caption</a> tag.
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>
</div>

<div id="caption"><h1 >Using the                                                           

&lt;caption&gt; tag                                                          

</h1></div>
      The <code class="codeline">caption</code> tag is only used to provide a 
      caption for a <a href="figure" >figure</a>, <a href="subfigure" >subfigure</a>, or a 
        <a href="table" >table</a>.  You can enter a somewhat lengthy 
        description of the figure with the 
        <code class="codeline">caption</code> tag. In contrast, using the 
        <a href="title" >title</a> tag you can enter only a brief title or label 
        that appears above a figure.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;figure id="fig1"&gt;
  &lt;media id="dog-pic" alt="A dog sitting on a bed"&gt;
    &lt;image mime-type="image/jpeg" src="image1.jpg"/&gt;
  &lt;/media&gt;
  &lt;caption&gt;
    This dog is sitting, unlike some dogs.
  &lt;/caption&gt;
&lt;/figure&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="figure" id="fig1">                                                          

<table border="0" cellpadding="0" cellspacing="0" align="center" width="50%">                                                          

<caption class="figure-caption" align="bottom">
<strong class="cnx_label">Figure 1: </strong>                                                          

This dog is sitting,                                                          

unlike some dogs.                                                          

</caption>                                                          

<tbody>
<tr><td class="inner-figure"><span class="media" id="dog-picture">                                                          

<img src="image1.jpg" id="dog-img" alt="A dog sitting on a bed"></span></td></tr>                                                          

</tbody>                                                          

</table>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="media">media</a>, <a href="footnote">footnote</a>, <a href="link">link</a>, <a href="newline">newline</a>, <a href="space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="figure">figure</a>, <a href="subfigure">subfigure</a>, <a href="table">table</a>, <a href="code">code</a>
</div>

<div id="subfigure"><h1 >Using the                                                           

&lt;subfigure&gt; tag                                                          

</h1></div>
  The <code class="codeline">subfigure</code> tag is used when you want 
  to include multiple figures, tables, or blocks of code within a 
  single <a href="figure" >figure</a> tag. You should use the 
        <code class="codeline">subfigure</code> tag only if the subfigures are 
  related and you want to display them together. The 
        <code class="codeline">subfigure</code> tag is similar to the 
        <a href="figure" >figure</a> tag, except that it cannot contain another 
        <code class="codeline">subfigure</code> tag.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;figure id="dogs-fig" orient="horizontal"&gt;
  &lt;title&gt;Some very cute dogs&lt;/title&gt;
  &lt;subfigure id="dogs-subfig1"&gt;
    &lt;media id="dog-1"                                                          

alt="A dog sitting on a bed"&gt;
      &lt;image mime-type="image/jpeg"                                                           

src="image1.jpg" /&gt;
    &lt;/media&gt;
  &lt;/subfigure&gt;
  &lt;subfigure id="dogs-subfig2"&gt;
    &lt;media id="dog-2"                                                          

alt="A dog looking on"&gt;
      &lt;image mime-type="image/jpeg"                                                           

src="image2.jpg" /&gt;
    &lt;/media&gt;
  &lt;/subfigure&gt;
&lt;/figure&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="figure" id="dogs-fig"><table cellspacing="0" cellpadding="0" width="50%" border="0" align="center">
<caption align="bottom" class="figure-caption"><strong class="cnx_label">Figure 1</strong></caption>
<thead><tr><th class="figure-name"><strong class="title">Some very cute dogs</strong></th></tr></thead>
<tbody><tr><td class="inner-figure"><table cellspacing="0" cellpadding="0" border="0" class="horizontal-subfigure">
<tfoot><tr>
<th class="horizontal-subfigure-caption"><strong class="cnx_label">(a) </strong></th>
<th class="horizontal-subfigure-caption"><strong class="cnx_label">(b) </strong></th>
</tr></tfoot>
<tbody><tr>
<td class="inner-horizontal-subfigure" id="dogs-subfig1"><span class="media" id="dog-1"><img src="image1.jpg" alt="A dog sitting on a bed"></span></td>
<td class="inner-horizontal-subfigure" id="dogs-subfig2"><span class="media" id="dog-2"><img src="image2.jpg" alt="A dog looking on"></span></td>
</tr></tbody>
</table></td></tr></tbody>
</table></div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>type</b> <i>(optional)</i>: 
                                                                

Defines the type of subfigure in order to give specialized control over numbering.                                                          

Subfigures of the same type are numbered in series (i.e., Figure 1(a), Figure 1(b)...).                                                          

Type can be used in conjunction with <a href="label" >label</a> so that subfigures of each                                                          

user-defined type appear with their own label. Type can be any user-defined value                                                           

that reflects the purpose of the subfigure.
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">                                                          

First, <code class="codeline">subfigure</code> may contain an optional                                                           

<a href="label" >label</a> tag, followed by an optional <a href="title" >title</a> tag.
        Next, it must contain:                                                          

<ul>                                                          

<li> One <a href="media" >media</a> tag, - OR -</li>                                                          
<li> One <a href="table" >table</a> tag, - OR - </li>                                                          
<li> One <a href="code" >code</a> tag.   </li>                                                          

</ul>
        Finally, <code class="codeline">figure</code> may contain an 
        optional <a href="caption" >caption</a> tag.
        </div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents"><a href="figure">figure</a></div>

<div id="preformat (block)"><h1 >Using the                                                           

&lt;preformat&gt; tag                                                          

</h1></div>
    The <code class="codeline">preformat</code> tag is used to insert a line or 
    block of pre-formatted text into a document.  This can be useful for 
    situations where explicit line breaks or character alignment is necessary.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="fav-poem"&gt;
  When I was in first grade, my favorite 
  poem went something like this:
  &lt;preformat id="pre-poem"&gt;
Roses are red
  Violets are blue
    Sugar is sweet
      And all girls have cooties!
  &lt;/preformat&gt; 
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
 <div class="para" id="fav-poem">
  When I was in first grade, my favorite poem 
  went something like this:
  <div id="pre-poem" class="preformat"><pre class="preformatted">
Roses are red
  Violets are blue
    Sugar is sweet
      And all girls have cooties!
  </pre></div> 
</div>
        
    
<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">block - The pre-formatted text will be set apart from the surrounding text (default).                                                           

If the display attribute is set to "block" or is absent, then an id is required.</li>                                                          
<li class="item">inline - The pre-formatted text will be included in the                                                           

current line of text.</li>                                                          
<li class="item">none - The pre-formatted text will not be displayed.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional for inline display preformat)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#title">title</a> (one, optional), <a href="#para">para</a>, <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a> (block display only), <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a> (block display only), <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, <a href="#definition">definition</a>, <a href="#example">example</a>, <a href="#figure">figure</a>, <a href="#table">table</a>, <a href="#rule">rule</a>, <a href="#equation">equation</a>, <a href="#exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#para">para</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#foreign">foreign</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, </div>

<div id="newline"><h1 >Using the                                                           

&lt;newline&gt; tag                                                          

</h1></div>
      The <code class="codeline">newline</code> tag is used to create an explicit line break in a body of text.  It can also be used to 
      insert one or more blank lines in the document.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="favorite-lyric"&gt;
  &lt;quote display="inline"&gt;All we 
  are is dust in the wind.&lt;/quote&gt;
  &lt;newline /&gt;
  - &lt;cite&gt;Kansas&lt;/cite&gt;
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
                                                          

<div class="para" id="favorite-lyric">
<span class="quote inline">"All we 
  are is dust in the wind."</span>
  <span class="newline"><br></span>
  - <cite class="cite">Kansas</cite>                                                          

</div>
        
      </div>

      
<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;exercise id="exercise1"&gt;
  &lt;problem id="ex1problem"&gt;
    &lt;para id="ex1para"&gt;
      Name three ways you can conserve water at home.
      &lt;newline count="2" /&gt;
      1.
      &lt;newline count="2" /&gt;
      2.
      &lt;newline count="2" /&gt;
      3.
    &lt;/para&gt;
  &lt;/problem&gt;
&lt;/exercise&gt;

&lt;exercise id="exercise2"&gt;
  &lt;problem id="ex2problem"&gt;
    &lt;para id="ex2para"&gt;
      In the space below, explain why water
      conservation is important for the environment.
      &lt;newline count="5" effect="underline" /&gt;
    &lt;/para&gt;
  &lt;/problem&gt;
&lt;/exercise&gt;        
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="exercise1" class="exercise">                                                          

<h3 class="exercise-header">                                                          

<span class="cnx_label">Exercise 1</span>                                                          

</h3>                                                          

<div class="problem" id="problem1">                                                          

<p id="ex1para" class="para">                                                          

Name three ways you can conserve water at home.<span class="newline"><br>                                                          

<br></span>                                                          

1.<span class="newline"><br>                                                          

<br></span>                                                          

2.<span class="newline"><br>                                                          

<br></span>                                                          

3.                                                          

</p>                                                          

</div>                                                          

</div>                                                          

<div id="exercise2" class="exercise">                                                          

<h3 class="exercise-header">                                                          

<span class="cnx_label">Exercise 2</span>                                                          

</h3>                                                          

<div class="problem" id="ex2problem">                                                          

<p id="ex2para" class="para">                                                          

In the space below, explain why water conservation is important for the environment.                                                          

<span class="newline underline"><hr>
<hr>
<hr>
<hr>
<hr></span>                                                          

</p>                                                          

</div>                                                          

</div>        


    
<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>count</b> <i>(optional)</i>: 
      
        The number of new lines to be inserted (default is "1").  Must be a positive integer.
        </li>
<li class="item">
<b>effect</b> <i>(optional)</i>: 
      The presentation style of the line.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">normal - A blank line is inserted (default).</li>                                                          
<li class="item">underline - An underlined line is inserted.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">                                                          

The <code class="codeline">newline</code> tag is an empty tag and does                                                           

not contain any children.
        </div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="preformat">preformat</a>, <a href="para">para</a>, <a href="title">title</a>, <a href="label">label</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="link">link</a>, <a href="emphasis">emphasis</a>, <a href="term">term</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="quote">quote</a>, <a href="foreign">foreign</a>, <a href="footnote">footnote</a>, <a href="note">note</a>, <a href="item">item</a>, <a href="code">code</a>, <a href="caption">caption</a>, <a href="commentary">commentary</a>, <a href="meaning">meaning</a>, <a href="entry">entry</a>
</div>

<div id="space"><h1 >Using the                                                           

&lt;space&gt; tag                                                          

</h1></div>
      The <code class="codeline">space</code> tag is used to create inline space within other elements, such as <a href="para" >para</a>.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;exercise id="chem-exercise"&gt; 
  &lt;problem id="chem-problem-1"&gt;
    &lt;para id="chem-para1"&gt;
      Fill in the blanks:
    &lt;/para&gt;
    &lt;para id="chem-para2"&gt; 
      A water molecule is made up of two 
      &lt;space count="10" effect="underline"/&gt;
      atoms and one
      &lt;space count="10" effect="underline"/&gt;
      atom.
    &lt;/para&gt;
  &lt;/problem&gt;
  &lt;solution id="chem-solution-1"&gt;
    &lt;para id="solution1"&gt; Hydrogen; Oxygen &lt;/para&gt;
  &lt;/solution&gt;
&lt;/exercise&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="exercise" id="chem-exercise">
<h2 class="exercise-header"><span class="cnx_label">Exercise 1</span></h2>
<div class="problem" id="chem-problem-1">
    <div class="para" id="chem-para1">
      Fill in the blanks:
    </div>
    <div class="para" id="chem-para2"> 
      A water molecule is made up of two 
	  <pre class="space underline"> 

</pre> atoms and one
	  <pre class="space underline"> 

</pre> atom.
	</div>
<div class="solution" id="chem-solution-1" style="display: none;">
<h3 class="solution-header"><span class="cnx_label">Solution</span></h3>
<p class="para" id="solution1"> Hydrogen; Oxygen </p>
</div>
<div class="solution-toggles" style="display: block;"><a href="#" onclick="toggleSolution('chem-exercise',1); return false;"><span class="solution-toggle">                                                          

[                                                          

Show Solution                                                          

]
        </span><span class="solution-toggle" style="display: none;">                                                          

[                                                           

Hide Solution                                                          

]
        </span></a></div>
</div>


    
<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>count</b> <i>(optional)</i>: 
      
        The number of spaces to be inserted (default is "1").  Must be a positive integer.
        </li>
<li class="item">
<b>effect</b> <i>(optional)</i>: 
      The presentation style of the blank space.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">normal - Blank space is inserted (default).</li>                                                          
<li class="item">underline - An underlined space is inserted.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">                                                          

The <code class="codeline">space</code> tag is an empty tag and does                                                           

not contain any children.
        </div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="preformat">preformat</a>, <a href="para">para</a>, <a href="title">title</a>, <a href="label">label</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="link">link</a>, <a href="emphasis">emphasis</a>, <a href="term">term</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="quote">quote</a>, <a href="foreign">foreign</a>, <a href="footnote">footnote</a>, <a href="note">note</a>, <a href="item">item</a>, <a href="code">code</a>, <a href="caption">caption</a>, <a href="commentary">commentary</a>, <a href="meaning">meaning</a>, <a href="entry">entry</a>
</div>

<div id="media"><h1 >Using the                                                           

&lt;media&gt; tag                                                          

</h1></div>
  The <code class="codeline">media</code> tag is used to insert media 
  objects into a CNXML document. The media objects can be images, 
  applets, movies, sounds, or any object with a valid <a href="#http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">MIME 
  type</a>.
  <div class="note">
<h3 class="note-header"><span class="cnx_label">Note: </span></h3>
Starting with version 0.6, the CNXML language does not permit URLs that contain
ampersand (&amp;) characters (i.e., http://cnx.org/example?i=1<b>&amp;</b>p=2).
Check all media <dfn class="term">src</dfn> URLs and replace any ampersands with the entity
reference "&amp;amp;". More information can be found on the
<a class="link" href="http://www.w3.org/TR/xhtml1/#C_12" target="_blank">W3C's page</a>.
</div>

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="dog_on_couch"
       alt="A dog sitting on a couch."&gt;
	   
  &lt;image mime-type="image/jpeg"
         src="image1.jpg" /&gt;
		 
&lt;/media&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<img src="image1.jpg" alt="A dog sitting on a couch">


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>alt</b> <i>(required)</i>: 
      
       "Alt" text is used by browsers                                                           

and other tools to make the content of images available to all                                                           

users, including visually impaired users with screen readers.                                                            

It is a text representation of the meaning of an image.                                                           

Remember, "alt" text replaces an image; it does not describe                                                           

it.
        </li>
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">block - The media will be set apart from the                                                           

surrounding text.</li>                                                          
<li class="item">inline - The media will be included in the                                                           

current line of text.</li>                                                          
<li class="item">none - The media will not be displayed.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>longdesc</b> <i>(optional)</i>: 
      
      The URL of a file containing a long description of the media. 
      Not all readers will be able to see your included media in
      their browser, either due to blindness, low-vision, or an
      environment that doesn't support the media. Some media are
      too complex to describe fully in a few words using the "alt"
      attribute, however. For media like charts and graphs that are
      important for understanding the material, use "longdesc" to point
      to a Web file that contains a full explanation of the media. 
        </li>
<li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a> (media must be block display), <a href="#para">para</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a> (media must be block display), <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#equation">equation</a>, <a href="#note">note</a> (media must be block display), <a href="#item">item</a>, <a href="#code">code</a> (media must be block display), <a href="#figure">figure</a>, <a href="#subfigure">subfigure</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#content">content</a> (media must be block display), <a href="#section">section</a> (media must be block display)</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;image&gt; tag                                                          

</h1></div>

<div class="para" id="cnx_eip_help_description">
      The <code class="codeline">image</code> tag is used to place
      image files, such as JPG, GIF, and PNG, into modules. Any image file with a valid
        <a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">MIME type</a>
      can be included on the page.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="frogue" 
       alt="A round frog doing a handstand."&gt;
  &lt;image mime-type="image/jpeg" 
         src="image1.jpg" /&gt;
&lt;/media&gt;
        </code></pre></div>      </div>
        <p class="para">Results in this display:</p>
                                                          

<span class="media" id="frogue"><img src="https://raw.githubusercontent.com/openstax/cnxml-help/main/image1.jpg" alt="A greyhound relaxing on a bed."></span>


<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="frogue" 
       alt="A round frog doing a handstand."&gt;
  &lt;image mime-type="image/jpeg" 
         src="image1.jpg" /&gt;
  &lt;image mime-type="application/postscript" 
         src="image1.eps" 
         for="pdf"/&gt;
&lt;/media&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<span class="media" id="greyhound"><img src="https://raw.githubusercontent.com/openstax/cnxml-help/main/image1.jpg" alt="A greyhound relaxing on a bed."></span>
        
<p class="additionalnote">This example demonstrates the use of the <code class="codeline">for</code> attribute to specify an alternate image for the PDF version
of the module. The Web-ready JPEG image, here used as the default option, will be displayed when viewing the module online and the second image, a higher-resolution EPS file, will be used for the PDF version.
</p>

<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>src</b> <i>(required)</i>: 
      
      The location of the image file. It must be a URL value. If the image is stored
      alongside the module, the file name itself is sufficient (e.g. "img.jpg").
        <div class="note">
<h3 class="note-header"><span class="cnx_label">Note: </span></h3>
Starting with version 0.6, the CNXML language does not permit URLs that contain
ampersand (&amp;) characters (i.e., http://cnx.org/example?i=1<b>&amp;</b>p=2).
Check all object <dfn class="term">src</dfn> URLs and replace any ampersands with the entity
reference "&amp;amp;". More information can be found on the
<a class="link" href="http://www.w3.org/TR/xhtml1/#C_12" target="_blank">W3C's page</a>.
</div>
        </li>
<li class="item">
<b>mime-type</b> <i>(required)</i>: 
      
      The MIME type of the image. This requried value tells each
      visitor's browser what sort of information is contained
      in the image.                                                          

The most commonly used image files and their corresponding MIME
        types are: "image/jpeg" (for .jpg images), "image/gif" (for .gif images), and
        "image/png" (for .png images).  A list of common Internet media MIME types can be found                                                          

<a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">here</a>.
        </li>
<li class="item">
<b>for</b> <i>(optional)</i>: 
      
      Specifies whether this object should be displayed in the online or PDF version of the content, or be used as the default media object.  
	  If there is no default media object present, then the <code class="codeline">&lt;media&gt;</code> element will only be displayed for the version(s) specified.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">default - This element is used for both PDF and online versions unless another, version-specific element is present (default).</li>                                                          
<li class="item">pdf - This element is used only for the PDF version of the content.</li>                                                          
<li class="item">online - This element is used only for the online version of the content.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>height</b> <i>(optional)</i>: 
      
      The height of the image in pixels. Must be a nonnegative integer.
        </li>
<li class="item">
<b>width</b> <i>(optional)</i>: 
      
      The width of the image in pixels. Must be a nonnegative integer.
        </li>
<li class="item">
<b>print-width</b> <i>(optional)</i>: 
      
      The width of the image for the PDF version of the module.  Must be specified as a number plus a unit of width (e.g., "5in").  
      Supported units include "in" (inches), "cm" (centimeters), "pt" (points) <a href="http://www-h.eng.cam.ac.uk/help/tpl/textprocessing/teTeX/latex/latex2e-html/ltx-86.html" target="_blank" class="link">and others</a>.  There is no 
      corresponding "print-height" attribute.  The height of the image in PDF will be determined proportionally. 
        </li>
<li class="item">
<b>thumbnail</b> <i>(optional)</i>: 
      
      The URL of an image file to be used as a thumbnail for the larger <code class="codeline">image</code>.  The thumbnail file will 
      automatically link to the larger <code class="codeline">image</code> file set in the "src" attribute.
        </li>
<li class="item">
<b>longdesc</b> <i>(optional)</i>: 
      
      The URL of a file containing a long description of the image.  
      Not all readers will be able to see your included media in
      their browser, either due to blindness, low-vision, or an
      environment that doesn't support the media. Some images are
      too complex to describe fully in a few words using the "alt"
      attribute, however. For images like charts and graphs that are
      important for understanding the material, use "longdesc" to point
      to a Web file that contains a full explanation of the image. 
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="param">param</a>, <a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>, Unicode text</div>
      <h2 class="para-header">
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="media">media</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>
</div>

<div id="audio"><h1 >Using the                                                           

&lt;audio&gt; tag                                                          

</h1></div>
      The <code class="codeline">audio</code> tag is used to place
      audio files, such as MP3, WAV, and AIFF, into modules. Any audio file with a valid
        <a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">MIME type</a>
      can be included on the page.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="chromatic-snd" display="block" 
       alt="A chromatic scale performed on
       the clarinet by Michael Lawrence"&gt;
  &lt;audio mime-type="audio/x-wav" 
         src="chromatic_slurred.wav" /&gt;
&lt;/media&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="media musical example">                                                          

<span class="cnx_label">Audio File:</span>                                                          

<a class="link" href="http://cnx.org/content/m12660/1.9/chromatic_slurred.wav">chromatic_slurred.wav</a>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>src</b> <i>(required)</i>: 
      
      The location of the audio file. It must be a URL value. If the audio is stored
      alongside the module, the file name itself can be used (e.g. "clip.mp3").
<div class="note">
<h3 class="note-header"><span class="cnx_label">Note: </span></h3>
Starting with version 0.6, the CNXML language does not permit URLs that contain
ampersand (&amp;) characters (i.e., http://cnx.org/example?i=1<b>&amp;</b>p=2).
Check all object <dfn class="term">src</dfn> URLs and replace any ampersands with the entity
reference "&amp;amp;". More information can be found on the
<a class="link" href="http://www.w3.org/TR/xhtml1/#C_12" target="_blank">W3C's page</a>.
</div>        
        </li>
<li class="item">
<b>mime-type</b> <i>(required)</i>: 
      
      The MIME type of the audio. This requried value tells each
      visitor's browser what sort of information is contained
      in the audio file.                                                          

A list of common Internet media MIME types can be found                                                          

<a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">here</a>.
        </li>
<li class="item">
<b>for</b> <i>(optional)</i>: 
      
      Specifies whether this object should be displayed in the online or PDF version of the content, or be used as the default media object.  
	  If there is no default object present, then the <code class="codeline">&lt;media&gt;</code> element will only be displayed for the version(s) specified.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">default - This element is used for both PDF and online versions unless another, version-specific element is present (default).</li>                                                          
<li class="item">pdf - This element is used only for the PDF version of the content.</li>                                                          
<li class="item">online - This element is used only for the online version of the content.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>standby</b> <i>(optional)</i>: 
      
      A message to display while the audio data is loading.
        </li>
<li class="item">
<b>autoplay</b> <i>(optional)</i>: 
      
      Toggles the audio file on or off autoplay mode.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">true - Plays the audio file automatically.</li>                                                          
<li class="item">false - Does not play the audio file automatically.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>loop</b> <i>(optional)</i>: 
      
      Toggles audio file looping.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">true - Loops the audio.</li>                                                          
<li class="item">false - Does not loop the audio (default).</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>controller</b> <i>(optional)</i>: 
      
      Toggles a timeline controller for the audio file.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">true - Displays a timeline controller.</li>                                                          
<li class="item">false - Does display a timeline controller.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>volume</b> <i>(optional)</i>: 
      
      Sets the volume of the audio file.  Must be an integer from 1 to 100 (default is "50").
        </li>
<li class="item">
<b>longdesc</b> <i>(optional)</i>: 
      
      The URL of a file containing a long description of the audio. 
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="param">param</a>, <a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="media">media</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>
</div>

<div id="video"><h1 >Using the                                                           

&lt;video&gt; tag                                                          

</h1></div>
      The <code class="codeline">video</code> tag is used to place
      video files, such as MPEG, AVI, and MOV, into modules. Any video file with a valid
        <a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">MIME type</a>
      can be included on the page.    

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="building-on-past"
       alt="Building on the past."&gt;
  &lt;video mime-type="video/mpeg" 
         src="Building_on_the_Past.mpg"
         autoplay="false"
         width="320" height="260" /&gt;
&lt;/media&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<span class="media" id="building-on-past">                                                          

<object width="320" height="260">                                                          

<param name="src" value="http://cnx.org/content/m12660/1.9/Building_on_the_Past.mpg">                                                          

<param name="autoplay" value="false">                                                          

<embed src="http://cnx.org/content/m12660/1.9/Building_on_the_Past.mpg" width="320" height="260" autoplay="false"></embed>                                                          

</object>                                                          

</span>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>src</b> <i>(required)</i>: 
      
      The location of the video file. It must be a URL value. If the video is stored
      alongside the module, the file name itself can be used (e.g. "clip.mp3").
        <div class="note">
<h3 class="note-header"><span class="cnx_label">Note: </span></h3>
Starting with version 0.6, the CNXML language does not permit URLs that contain
ampersand (&amp;) characters (i.e., http://cnx.org/example?i=1<b>&amp;</b>p=2).
Check all object <dfn class="term">src</dfn> URLs and replace any ampersands with the entity
reference "&amp;amp;". More information can be found on the
<a class="link" href="http://www.w3.org/TR/xhtml1/#C_12" target="_blank">W3C's page</a>.
</div>
        </li>
<li class="item">
<b>mime-type</b> <i>(required)</i>: 
      
      The MIME type of the video. This requried value tells each
      visitor's browser what sort of information is contained
      in the video file.                                                          

A list of common Internet media MIME types can be found                                                          

<a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">here</a>.
        </li>
<li class="item">
<b>for</b> <i>(optional)</i>: 
      
      Specifies whether this object should be displayed in the online or PDF version of the content, or be used as the default media object.  
	  If there is no default media object present, then the <code class="codeline">&lt;media&gt;</code> element will only be displayed for the version(s) specified.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">default - This element is used for both PDF and online versions unless another, version-specific element is present (default).</li>                                                          
<li class="item">pdf - This element is used only for the PDF version of the content.</li>                                                          
<li class="item">online - This element is used only for the online version of the content.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>standby</b> <i>(optional)</i>: 
      
      A message to display while the video data is loading.
        </li>
<li class="item">
<b>autoplay</b> <i>(optional)</i>: 
      
      Toggles the video file on or off autoplay mode.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">true - Plays the video file automatically.</li>                                                          
<li class="item">false - Does not play the video file automatically.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>loop</b> <i>(optional)</i>: 
      
      Toggles video file looping.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">true - Loops the video.</li>                                                          
<li class="item">false - Does not loop the video (default).</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>controller</b> <i>(optional)</i>: 
      
      Toggles a timeline controller for the video file.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">true - Displays a timeline controller.</li>                                                          
<li class="item">false - Does not display a timeline controller.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>volume</b> <i>(optional)</i>: 
      
      Sets the volume of the video file.  Default is any integer from 1 to 100 (default is "50").
        </li>
<li class="item">
<b>height</b> <i>(optional)</i>: 
      
      The height of the video in pixels.
        </li>
<li class="item">
<b>width</b> <i>(optional)</i>: 
      
      The width of the video in pixels.
        </li>
<li class="item">
<b>longdesc</b> <i>(optional)</i>: 
      
      The URL of a file containing a long description of the video. 
      Not all readers will be able to see your included media in
      their browser, either due to blindness, low-vision, or an
      environment that doesn't support the media. Some videos are
      too complex to describe fully in a few words using the "alt"
      attribute, however. For videos that are
      important for understanding the material, use "longdesc" to point
      to a Web file that contains a full explanation of the video. 
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="param">param</a>, <a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="media">media</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>
</div>

<div id="java-applet"><h1 >Using the                                                           

&lt;java-applet&gt; tag                                                          

</h1></div>
      The <code class="codeline">java-applet</code> tag is used to place
      Java applets into modules. 

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="complex-sinusoid"
       alt="A Complex Sinusoid"&gt;
  &lt;java-applet mime-type="application/x-java-applet"                                                          

code="PhasorDemo.class"                                                          

width="400"                                                          

height="500" /&gt;
&lt;/media&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<span class="media" id="java-example">                                                          

<applet codebase="http://cnx.org/content/m12660/1.9/" code="PhasorDemo.class" id="complex-sinusoid" alt="A Complex Sinusoid" width="400" height="500"></applet>                                                          

</span>


      <p id="additionalnote" class="para">
      Additional Notes
      </p>
    
<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>code</b> <i>(required)</i>: 
      
      This attribute specifies either the name of the class file that contains the applet's compiled applet subclass or the path to 
      get the class, including the class file itself.
        </li>
<li class="item">
<b>mime-type</b> <i>(required)</i>: 
      
        The MIME type of the Java object, e.g., "application/x-java-applet". This requried value tells each
        visitor's browser what sort of information is contained
        in the object. A list of common Internet media MIME types can be found                                                          

<a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">here</a>.
        </li>
<li class="item">
<b>for</b> <i>(optional)</i>: 
      
      Specifies whether this object should be displayed in the online or PDF version of the content, or be used as the default media object.  
	  If there is no default object present, then the <code class="codeline">&lt;media&gt;</code> element will only be displayed for the version(s) specified.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">default - This element is used for both PDF and online versions unless another, version-specific element is present (default).</li>                                                          
<li class="item">pdf - This element is used only for the PDF version of the content.</li>                                                          
<li class="item">online - This element is used only for the online version of the content.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>codebase</b> <i>(optional)</i>: 
      
      A URI specifying the where the applet's files are located.  If this attribute is not set, the browser will by default assume the 
      applet's files are located in the current directory. 
        </li>
<li class="item">
<b>archive</b> <i>(optional)</i>: 
      
      A comma-separated list of URIs for archives containing classes and other resources that will be "preloaded".
        </li>
<li class="item">
<b>name</b> <i>(optional)</i>: 
      
      This attribute specifies a name for the applet instance, which makes it possible for applets on the same page to find (and 
      communicate with) each other.
        </li>
<li class="item">
<b>src</b> <i>(optional)</i>: 
      
      The location of the Java object file. It must be a URL value. If the Java object is stored
      alongside the module, the file name itself can be used.
        <div class="note">
<h3 class="note-header"><span class="cnx_label">Note: </span></h3>
Starting with version 0.6, the CNXML language does not permit URLs that contain
ampersand (&amp;) characters (i.e., http://cnx.org/example?i=1<b>&amp;</b>p=2).
Check all object <dfn class="term">src</dfn> URLs and replace any ampersands with the entity
reference "&amp;amp;". More information can be found on the
<a class="link" href="http://www.w3.org/TR/xhtml1/#C_12" target="_blank">W3C's page</a>.
</div>
        </li>
<li class="item">
<b>height</b> <i>(optional)</i>: 
      
      The height of the Java applet in pixels.
        </li>
<li class="item">
<b>width</b> <i>(optional)</i>: 
      
      The width of the Java applet in pixels.
        </li>
<li class="item">
<b>longdesc</b> <i>(optional)</i>: 
      
      The URL of a file containing a long description of the applet. 
      Not all readers will be able to see your included media in
      their browser, either due to blindness, low-vision, or an
      environment that doesn't support the media. Some applets are
      too complex to describe fully in a few words using the "alt"
      attribute, however. For applets that are
      important for understanding the material, use "longdesc" to point
      to a Web file that contains a full explanation of the applet. 
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="param">param</a>, <a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="media">media</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>
</div>

<div id="labview"><h1 >Using the                                                           

&lt;labview&gt; tag                                                          

</h1></div>
      The <code class="codeline">labview</code> tag is used to place
      LabVIEW files (*.vi) into modules.
      
<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="dist-vi" display="block" 
    alt="Probability distrubutions"&gt;
  &lt;labview mime-type="application/x-labview-vi" 
    viname="common_distributions.viinfo" 
    version="7.0" src="Common_Distributions.vi" /&gt;
&lt;/media&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="media labview example">
<span class="cnx_label">LabVIEW Example:                                                          

</span>
       (<a href="http://cnx.org/content/m11601/1.24/common_distributions.viinfo">run</a>) (<a href="http://cnx.org/content/m11601/1.24/Common_Distributions.vi">source</a>)                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>src</b> <i>(required)</i>: 
      
      The location of the LabVIEW file. It must be a URL value. If the LabVIEW file is stored
      alongside the module, the file name itself can be used (e.g. "file.vi").
        <div class="note">
<h3 class="note-header"><span class="cnx_label">Note: </span></h3>
Starting with version 0.6, the CNXML language does not permit URLs that contain
ampersand (&amp;) characters (i.e., http://cnx.org/example?i=1<b>&amp;</b>p=2).
Check all object <dfn class="term">src</dfn> URLs and replace any ampersands with the entity
reference "&amp;amp;". More information can be found on the
<a class="link" href="http://www.w3.org/TR/xhtml1/#C_12" target="_blank">W3C's page</a>.
</div>
</li>
<li class="item">
<b>viname</b> <i>(required)</i>: 
      
      Sets the path to the executable LabVIEW file.
        </li>
<li class="item">
<b>version</b> <i>(required)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">7.0 - Specifies that the version of the LabVIEW file is 7.0.</li>                                                          
<li class="item">8.0 - Specifies that the version of the LabVIEW file is 8.0.</li>                                                          
<li class="item">8.2 - Specifies that the version of the LabVIEW file is 8.2.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>mime-type</b> <i>(required)</i>: 
      
      The MIME type of the LabVIEW file, e.g., "application/x-labview-vi". This requried value tells each
      visitor's browser what sort of information is contained
      in the LabVIEW file.                                                          

A list of common Internet media MIME types can be found                                                          

<a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">here</a>.
        </li>
<li class="item">
<b>for</b> <i>(optional)</i>: 
      
      Specifies whether this object should be displayed in the online or PDF version of the content, or be used as the default media object.  
	  If there is no default media object present, then the <code class="codeline">&lt;media&gt;</code> element will only be displayed for the version(s) specified.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">default - This element is used for both PDF and online versions unless another, version-specific element is present (default).</li>                                                          
<li class="item">pdf - This element is used only for the PDF version of the content.</li>                                                          
<li class="item">online - This element is used only for the online version of the content.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>height</b> <i>(optional)</i>: 
      
      The height of the LabVIEW file in pixels.
        </li>
<li class="item">
<b>width</b> <i>(optional)</i>: 
      
      The width of the LabVIEW file in pixels.
        </li>
<li class="item">
<b>longdesc</b> <i>(optional)</i>: 
      
        The URL of a file containing a long description of the LabVIEW file. 
        Not all readers will be able to see your included media in
        their browser, either due to blindness, low-vision, or an
        environment that doesn't support the media. Some media are
        too complex to describe fully in a few words using the "alt"
        attribute, however. For media like charts and graphs that are
        important for understanding the material, use "longdesc" to point
        to a Web file that contains a full explanation of the media. 
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="param">param</a>, <a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="media">media</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>
</div>

<div id="cnx_module_header"><h1 >Using the                                                           

&lt;param&gt; tag                                                          

</h1></div>

<div class="para" id="cnx_eip_help_description">
  The <code class="codeline">param</code> tag is used to pass parameters 
  to the various types of media elements.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="chromatic-snd" display="block" 
       alt="A chromatic scale performed on
       the clarinet by Michael Lawrence"&gt;
  &lt;audio mime-type="audio/x-wav" 
         src="chromatic_slurred.wav"&gt;
    &lt;param name="title" value="Chromatic Scale" /&gt;
  &lt;/audio&gt;
&lt;/media&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="media musical example">                                                          

<span class="cnx_label">Audio File:</span>                                                          

<i><a class="link" href="http://cnx.org/content/m12660/1.9/chromatic_slurred.wav">Chromatic Scale</a></i>                                                          

</div>
        
      Compare this output to the output of an <a href="audio" >audio</a> tag without a title <code class="codeline">param</code>.
    
<h2 class="list-header">
</h2>
<ul class="bullet">
<li class="item">
<b>name</b> <i>(required)</i>: 
      
    The attribute name of the parameter.
        </li>
<li class="item">
<b>value</b> <i>(required)</i>: 
      
    The value for the parameter.
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">

</h2>
<div class="para" id="cnx_eip_help_children">
    The <code class="codeline">param</code> tag is an empty tag and does 
    not contain any children.
        </div>
      <h2 class="para-header">

</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>
</div>

<div id="download"><h1 >Using the                                                           

&lt;download&gt; tag                                                          

</h1></div>
      The <code class="codeline">download</code> tag is used to 
      insert a link to a file download. The file can be located
      in the module directory itself, or another location
      on the Web.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;media id="course-syl" 
       alt="Business Ethics Course Syllabus"&gt;
  &lt;download mime-type="application/msword"                                                           

src="Business Ethics Spring 2007.doc"/&gt;
&lt;/media&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="media" id="course-syl">                                                          

<object>                                                          

<span class="cnx_label">Media File: </span>                                                          

<a class="link" href="http://cnx.org/content/m14059/1.7/Business%20Ethics%20Spring%202007.doc">Business Ethics Spring 2007.doc</a>                                                          

</object>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>src</b> <i>(required)</i>: 
      
      The location of the file. It must be a URL value. If the file is stored
      alongside the module, the file name itself can be used (e.g. "report.doc").
        <div class="note">
<h3 class="note-header"><span class="cnx_label">Note: </span></h3>
Starting with version 0.6, the CNXML language does not permit URLs that contain
ampersand (&amp;) characters (i.e., http://cnx.org/example?i=1<b>&amp;</b>p=2).
Check all object <dfn class="term">src</dfn> URLs and replace any ampersands with the entity
reference "&amp;amp;". More information can be found on the
<a class="link" href="http://www.w3.org/TR/xhtml1/#C_12" target="_blank">W3C's page</a>.
</div>
        </li>
<li class="item">
<b>mime-type</b> <i>(required)</i>: 
      
      The MIME type of the file. This requried value tells each
      visitor's browser what sort of information is contained
      in the file.                                                          

A list of common Internet media MIME types can be found                                                          

<a href="http://www.duke.edu/websrv/file-extensions.html" target="_blank" class="link">here</a>.
        </li>
<li class="item">
<b>for</b> <i>(optional)</i>: 
      
      Specifies whether this object should be displayed in the online or PDF version of the content, or be used as the default media object.  
	  If there is no default object present, then the <code class="codeline">&lt;media&gt;</code> element will only be displayed for the version(s) specified.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">default - This element is used for both PDF and online versions unless another, version-specific element is present (default).</li>                                                          
<li class="item">pdf - This element is used only for the PDF version of the content.</li>                                                          
<li class="item">online - This element is used only for the online version of the content.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>longdesc</b> <i>(optional)</i>: 
      
      The URL of a file containing a long description of the download. 
      Not all readers will be able to see your included media in
      their browser, either due to blindness, low-vision, or an
      environment that doesn't support the media. Some media are
      too complex to describe fully in a few words using the "alt"
      attribute, however. For media like charts and graphs that are
      important for understanding the material, use "longdesc" to point
      to a Web file that contains a full explanation of the media. 
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="param">param</a>, <a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="media">media</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>
</div>

<div id="emphasis"><h1 >Using the                                                           

&lt;emphasis&gt; tag                                                          

</h1></div>
  The <code class="codeline">emphasis</code> tag is used to identify text 
  in a CNXML document that you want or need to emphasize. Please 
  note that this tag refers to <i>semantic</i> emphasis and not to 
  any specific font, since different style sheets may render 
  emphasized text using different fonts and styles.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="emphexample"&gt;
  In addition to bananas and ice cream, a 
  proper banana split requires whipped cream, 
  nuts, &lt;emphasis&gt;and&lt;/emphasis&gt;
  cherries.  Remember that the quality of
  the dessert depends on the ice cream, so do 
  &lt;emphasis effect="italics"&gt;not&lt;/emphasis&gt;
  use a generic brand.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p class="para" id="emphexample">
       In addition to bananas and ice cream, a 
       proper banana split requires whipped cream, 
       nuts, <em class="emphasis">and</em> cherries.  
       Remember that the quality of the dessert 
       depends on the ice cream, so do                                                           

<i class="emphasis">not</i> use a generic 
       brand.                                                          

</p>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>effect</b> <i>(optional)</i>: 
      
    A style to apply to the emphasized text.                                                          

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">bold - The text will be boldface (default).</li>                                                          
<li class="item">italics - The text will be italicized.</li>                                                          
<li class="item">underline - The text will be underlined.</li>                                                          
<li class="item">smallcaps - The text will be capitalized using small capitals.</li>                                                          
<li class="item">normal - Do not apply a text effect.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a>, <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="quote(inline)"><h1 >Using the                                                           

&lt;quote&gt; tag                                                          

</h1></div>
  The <code class="codeline">quote</code> tag is used to insert a 
  quotation, either inline or set apart in a block.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="quoteexample"&gt;
  &lt;title&gt; To be or not to be...&lt;/title&gt;
  &lt;quote id="hamlet-quote"
         url='http://tinyurl.com/bu393'&gt; 
  "To be, or not to be: that is the question: 
  Whether 'tis nobler in the mind to suffer 
  The slings and arrows of outrageous fortune, 
  Or to take arms against a sea of troubles, 
  And by opposing end them?"&lt;/quote&gt;
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<h3 class="para-header">                                                          

<strong class="title"> To be or not to be...</strong>                                                          

</h3>                                                          

<div class="para" id="quoteexample">                                                          

<blockquote id="hamlet-quote" class="quote" cite="http://tinyurl.com/bu393">
  "To be, or not to be: that is the question: Whether 'tis nobler in the mind
  to suffer The slings and arrows of outrageous fortune, Or to take arms against
  a sea of troubles, And by opposing end them?"                                                          

<span class="quote-source">[<a class="link" href="http://tinyurl.com/bu393">source</a>]</span>                                                          

</blockquote>                                                          

</div>
        
	  
<h2 class="example-header"><span class="cnx_label">Example</span></h2>
		<p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="famous-quote"&gt;
  One of Shakespeare's most famous quotes is
  &lt;quote display="inline"&gt;To be or not to be,
  that is the question.&lt;/quote&gt;
&lt;/para&gt;   
		</code></pre></div>
	    <p class="para">Results in this display:</p>
		<p class="para" id="famous-quote">One of Shakespeare's most famous quotes is <span class="quote inline">"To be or not to be, that is the question."</span></p>
		
    
<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">block - The quote will be set apart from the surrounding text (default).                                                          

If the display attribute is set to "block" or is absent, then an id is required.</li>                                                          
<li class="item">inline - The quote will be included in the                                                           

current line of text and will be surrounded by quotation marks.</li>                                                          
<li class="item">none - The quote will not be displayed.</li>                                                          

</ul></div>
        </li>
<li>
<i>Optional linking attributes (used to link to a quote's source):</i><div id="cnx_eip_help_linking_attributes_list" class="list"><ul class="bullet">
<li class="item">
<b>url</b> <i>(optional)</i>: 
      A Web path being linked to.  Verify that the location is stable and will not change.  You cannot use the "url" attribute in 
      combination with the "document", "target-id", "resource", or "version" attributes.
    </li>
<li class="item">
<b>document</b> <i>(optional)</i>: 
      The id of the module or collection being linked to (default is the present module).
    </li>
<li class="item">
<b>target-id</b> <i>(optional)</i>: 
      The id of an element in a module or collection, such as a section or an image (default is the root element of the target module 
      or collection).  Can refer to an element in the present module or, alternately, an element on a separate module if the 
      "document" attribute has been specified.  You cannot use the "target-id" attribute in combination with the "resource" attribute.
    </li>
<li class="item">
<b>resource</b> <i>(optional)</i>: 
      The name of a resource, such as a supplemental PDF or text document (default is nothing).  The resource must be a part of the 
      present module or, if the "document" attribute has been specified, must be part of the target module.
    </li>
<li class="item">
<b>version</b> <i>(optional)</i>: 
      The version of the module or collection being linked to (default is the latest version of the module or collection).  Can refer 
      to the module you are on or, alternately, a separate module or collection if the "document" attribute has been specified.
    </li>
<li class="item">
<b>window</b> <i>(optional)</i>: 
      <i>Possible values:</i>
<div class="list"><ul class="bullet">
<li class="item">replace - The code will navigate to the reference URL in the same current window (default).</li>
<li class="item">new - The code will be navigate to the reference URL in a new window</li>
</ul></div>
</li>
</ul></div>
</li>
<li class="item">
<b>type</b> <i>(optional)</i>: 
      
        The type of quote. Can be any user-defined value. You decide the value                                                           

of "type". The value should reflect the purpose of the quote. 
        </li>
<li class="item">
<b>id</b> <i>(optional for inline display quotes)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#para">para</a>, <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a> (block display only), <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a> (block display only), <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, <a href="#definition">definition</a>, <a href="#example">example</a>, <a href="#figure">figure</a>, <a href="#table">table</a>, <a href="#rule">rule</a>, <a href="#equation">equation</a>, <a href="#exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="foreign"><h1 >Using the                                                           

&lt;foreign&gt; tag                                                          

</h1></div>
  The <code class="codeline">foreign</code> tag is used to identify any 
  text that is a foreign word or phrase.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="spanish-hello"&gt;
  In Spanish speaking countries you may hear 
  people say &lt;foreign&gt;hola amigo&lt;/foreign&gt;, 
  which means 'hello friend'.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p id="spanish-hello" class="para">
      In Spanish speaking countries you may hear people say                                                          

<span class="foreign">hola amigo</span>, which means 'hello friend'.                                                          

</p>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li>
<i>Optional linking attributes (used to link to a translation or other source):</i><div id="cnx_eip_help_linking_attributes_list" class="list"><ul class="bullet">
<li class="item">
<b>url</b> <i>(optional)</i>: 
      A Web path being linked to.  Verify that the location is stable and will not change.  You cannot use the "url" attribute in 
      combination with the "document", "target-id", "resource", or "version" attributes.
    </li>
<li class="item">
<b>document</b> <i>(optional)</i>: 
      The id of the module or collection being linked to (default is the present module).
    </li>
<li class="item">
<b>target-id</b> <i>(optional)</i>: 
      The id of an element in a module or collection, such as a section or an image (default is the root element of the target module 
      or collection).  Can refer to an element in the present module or, alternately, an element on a separate module if the 
      "document" attribute has been specified.  You cannot use the "target-id" attribute in combination with the "resource" attribute.
    </li>
<li class="item">
<b>resource</b> <i>(optional)</i>: 
      The name of a resource, such as a supplemental PDF or text document (default is nothing).  The resource must be a part of the 
      present module or, if the "document" attribute has been specified, must be part of the target module.
    </li>
<li class="item">
<b>version</b> <i>(optional)</i>: 
      The version of the module or collection being linked to (default is the latest version of the module or collection).  Can refer 
      to the module you are on or, alternately, a separate module or collection if the "document" attribute has been specified.
    </li>
<li class="item">
<b>window</b> <i>(optional)</i>: 
      <i>Possible values:</i>
<div class="list"><ul class="bullet">
<li class="item">replace - The code will navigate to the reference URL in the same current window (default).</li>
<li class="item">new - The code will be navigate to the reference URL in a new window</li>
</ul></div>
</li>
</ul></div>
</li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a>, <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>
<div id="code"><h1 >Using the                                                           

&lt;code&gt; tag                                                          

</h1></div>
      The <code class="codeline">code</code> tag is used to insert a line or 
      block of computer code (for example a command) into a document.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="codeexample"&gt;
  Enter the command &lt;code&gt;ls /etc&lt;/code&gt; to
  get a listing of configuration files.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p class="para" id="cd1">                                                          

Enter the command <code class="codeline">ls /etc</code> to                                                          

get a listing of configuration files.                                                          

</p>


<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;code display="block" id="popup"&gt;
   function popUp() {
       var popmsg = 'Hello &amp;amp; goodbye';
       alert($popmsg);
   }
&lt;/code&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="popup" class="code"><pre class="codeblock"><code>
   function popUp() {
       var popmsg = 'Hello &amp; goodbye';
       alert($popmsg);
   }                                                          

</code></pre></div>
        
      <p id="cnx_eip_help_code_escaping_cdata" class="para">
      Note that ampersand and angle bracket characters (<code class="codeline">&amp;</code>, <code class="codeline">&lt;</code>, and <code class="codeline">&gt;</code>) must be 
        <dfn class="term">escaped</dfn>.  Their escaped equivalents are <code class="codeline">&amp;amp;</code>, <code class="codeline">&amp;lt;</code>, and <code class="codeline">&amp;gt;</code>,
       respectively.  Alternatively,                                                           

one can insert <code class="codeline">&lt;![CDATA[</code> before                                                           

the code text and <code class="codeline">]]&gt;</code> after it                                                           

to eliminate the need for escaping.
      </p>
    
<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">inline - The code will be included in the                                                           

current line of text (default).</li>                                                          
<li class="item">block - The code will be set apart from the                                                           

surrounding text. If the display attribute is set to "block", then an id is required.</li>
		    <li class="item">none - The code will not be displayed.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>lang</b> <i>(optional)</i>: 
      
        Defines the language contained within the code block, e.g. "PHP," "Visual C#,"
        or "FORTRAN."
        </li>
<li class="item">
<b>id</b> <i>(required for block display code)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#label">label</a> (one, optional), <a href="#title">title</a> (one, optional), <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a> (block display only), <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, <a href="#caption">caption</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#title">title</a> (one, optional), <a href="#label">label</a> (one, optional), <a href="#preformat">preformat</a> (code must be block display), <a href="#para">para</a>, <a href="#cite-title">cite-title</a>, <a href="#cite">cite</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a> (code must be block display), <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a> (code must be block display), <a href="#item">item</a>, <a href="#code">code</a>, <a href="#figure">figure</a>, <a href="#subfigure">subfigure</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>, <a href="#content">content</a> (code must be block display), <a href="#section">section</a> (code must be block display), <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="sub"><h1 >Using the                                                           

&lt;sub&gt; tag                                                          

</h1></div>
      The <code class="codeline">sub</code> tag is used to display subscript text. It should not be used to
      markup mathematical expressions; instead, use <a href="#http://cnx.org/content/m9008/latest/" target="_blank" class="link">
      Content MathML</a> to create expressions with subscripts.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="directionse"&gt;
  The northern tip of the lake, or
  Tip&lt;sub&gt;North&lt;/sub&gt;, 
  is 10 miles south of the campsite.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p class="para" id="directions">                                                          

The northern tip of the lake, or Tip<sub class="sub">North</sub>, is 10 miles south of the campsite.                                                          

</p>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a>, <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sup">sup</a>, <a href="#sub">sub</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="sup"><h1 >Using the                                                           

&lt;sup&gt; tag                                                          

</h1></div>
     <p> The <code class="codeline">sup</code> tag is used to display superscript text.  It should not be used to
      markup mathematical exponents; instead, use Content MathML to create exponents and math with superscripts.</p>

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div><pre class="codeblock"><code>
&lt;para id="armstrong"&gt;
  Neil Armstrong was the 1&lt;sup&gt;st&lt;/sup&gt; 
  man on the moon.
&lt;/para&gt; 

        </code></pre></div>

        <p class="para">Results in this display:</p>                                                          

<p class="para" id="armstrong">                                                          

Neil Armstrong was the 1<sup class="sup">st</sup> man on the moon.                                                          

</p>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a>, <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sup">sup</a>, <a href="#sub">sub</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="preformat(inline)"><h1 >Using the                                                           

&lt;preformat&gt; tag                                                          

</h1></div>
    The <code class="codeline">preformat</code> tag is used to insert a line or 
    block of pre-formatted text into a document.  This can be useful for 
    situations where explicit line breaks or character alignment is necessary.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="fav-poem"&gt;
  When I was in first grade, my favorite 
  poem went something like this:
  &lt;preformat id="pre-poem"&gt;
Roses are red
  Violets are blue
    Sugar is sweet
      And all girls have cooties!
  &lt;/preformat&gt; 
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
 <div class="para" id="fav-poem">
  When I was in first grade, my favorite poem 
  went something like this:
  <div id="pre-poem" class="preformat"><pre class="preformatted">
Roses are red
  Violets are blue
    Sugar is sweet
      And all girls have cooties!
  </pre></div> 
</div>
        
      </div>     
    
<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>display</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">block - The pre-formatted text will be set apart from the surrounding text (default).                                                           

If the display attribute is set to "block" or is absent, then an id is required.</li>                                                          
<li class="item">inline - The pre-formatted text will be included in the                                                           

current line of text.</li>                                                          
<li class="item">none - The pre-formatted text will not be displayed.</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional for inline display preformat)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#title">title</a> (one, optional), <a href="#para">para</a>, <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a> (block display only), <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a> (block display only), <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, <a href="#definition">definition</a>, <a href="#example">example</a>, <a href="#figure">figure</a>, <a href="#table">table</a>, <a href="#rule">rule</a>, <a href="#equation">equation</a>, <a href="#exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#content">content</a>, <a href="#section">section</a>, <a href="#para">para</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#example">example</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#entry">entry</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#foreign">foreign</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, </div>

<div id="link"><h1 >Using the                                                           

&lt;link&gt; tag                                                          

</h1></div>
  The <code class="codeline">link</code> tag is used to insert links to 
  internal or external locations or resources.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="linkexample"&gt;
  There are many ways to grill
  &lt;link document="m10275" version="2.1"&gt;a good 
  steak&lt;/link&gt;. My favorite can be found
  &lt;link url="http://en.wikibooks.org/" 
  window="new"&gt;on Wikibooks&lt;/link&gt;.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p id="linkexample" class="para">
    There are many ways to grill <a href="#http://cnx.org/content/m10275/2.1">a good steak</a>.
    My favorite can be found <a href="#http://en.wikibooks.org/" target="_blank">on Wikibooks</a>.                                                          

</p>
        
<div class="note">
        <h3 class="note-header"><span class="cnx_label">Note: </span></h3>
        Links must provide a target, so one of the following attributes
        must be defined: "url", "document", "target-id", "resource", or "version".
      </div>
      <div class="note">
<h3 class="note-header"><span class="cnx_label">Note: </span></h3>
Starting with version 0.6, the CNXML language does not permit URLs that contain
ampersand (&amp;) characters (i.e., http://cnx.org/example?i=1<b>&amp;</b>p=2).
Check all URLs and replace any ampersands with the entity
reference "&amp;amp;". More information can be found on the
<a class="link" href="http://www.w3.org/TR/xhtml1/#C_12" target="_blank">W3C's page</a>.
</div>
    
<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li class="item">
<b>url</b> <i>(conditional)</i>: 
      A Web path being linked to.  Verify that the location is stable and will not change.  You cannot use the "url" attribute in 
      combination with the "document", "target-id", "resource", or "version" attributes.
    </li>
<li class="item">
<b>document</b> <i>(conditional)</i>: 
      The id of the module or collection being linked to (default is the present module).
    </li>
<li class="item">
<b>target-id</b> <i>(conditional)</i>: 
      The id of an element in a module or collection, such as a section or an image (default is the root element of the target module 
      or collection).  Can refer to an element in the present module or, alternately, an element on a separate module if the 
      "document" attribute has been specified.  You cannot use the "target-id" attribute in combination with the "resource" attribute.
    </li>
<li class="item">
<b>resource</b> <i>(conditional)</i>: 
      The name of a resource, such as a supplemental PDF or text document (default is nothing).  The resource must be a part of the 
      present module or, if the "document" attribute has been specified, must be part of the target module.
    </li>
<li class="item">
<b>version</b> <i>(conditional)</i>: 
      The version of the module or collection being linked to (default is the latest version of the module or collection).  Can refer 
      to the module you are on or, alternately, a separate module or collection if the "document" attribute has been specified.
    </li>
<li class="item">
<b>window</b> <i>(optional)</i>: 
      <i>Possible values:</i>
<div class="list"><ul class="bullet">
<li class="item">replace - The code will navigate to the reference URL in the same current window (default).</li>
<li class="item">new - The code will be navigate to the reference URL in a new window</li>
</ul></div>
</li>
<li class="item">
<b>strength</b> <i>(optional)</i>: 
                                                                

<i>Possible values:</i>
<div class="list"><ul class="bullet">                                                          

<li class="item">1 - Sets link strength to 1 (the weakest)</li>                                                          
<li class="item">2 - Sets link strength to 2 (medium strength)</li>                                                          
<li class="item">3 - Sets link strength to 3 (the strongest)</li>                                                          

</ul></div>
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a>, <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>
</div>

<div id="cite"><h1 >Using the                                                           

&lt;cite&gt; tag                                                          

</h1></div>
    The <code class="codeline">cite</code> tag is used to create
    citations to other materials. It should be used in
    in conjunction with the <a href="#cite-title">cite-title</a>
    element to set the title apart from the rest of the
    citation.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;cite&gt;
  &lt;cite-title&gt;A Tale of Two Cities&lt;/cite-title&gt;
  by Charles Dickens
&lt;/cite&gt;
is a classic novel.
        </code></pre>
        <p class="para">Results in this display:</p>                                                          

<p id="citeexample" class="para">                                                          

<cite class="cite"><span class="cite-title"><i>A Tale of Two Cities</i></span>                                                          

by Charles Dickens                                                          

</cite>
is a classic novel.                                                          

</p>


<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="citeexample2"&gt; This article was taken from 
  &lt;cite window="new" url="http://www.cnn.com"&gt;
    CNN.com
  &lt;/cite&gt;.
&lt;/para&gt; 
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p id="citeexample2" class="para">                                                          

This article was taken from <cite class="cite">CNN.com [<a target="_blank" class="link newwindow" href="http://www.cnn.com">link</a>]</cite>.                                                          

</p>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li>
<i>Optional linking attributes (used to link to a citation's source):</i><div id="cnx_eip_help_linking_attributes_list" class="list"><ul class="bullet">
<li class="item">
<b>url</b> <i>(optional)</i>: 
      A Web path being linked to.  Verify that the location is stable and will not change.  You cannot use the "url" attribute in 
      combination with the "document", "target-id", "resource", or "version" attributes.
    </li>
<li class="item">
<b>document</b> <i>(optional)</i>: 
      The id of the module or collection being linked to (default is the present module).
    </li>
<li class="item">
<b>target-id</b> <i>(optional)</i>: 
      The id of an element in a module or collection, such as a section or an image (default is the root element of the target module 
      or collection).  Can refer to an element in the present module or, alternately, an element on a separate module if the 
      "document" attribute has been specified.  You cannot use the "target-id" attribute in combination with the "resource" attribute.
    </li>
<li class="item">
<b>resource</b> <i>(optional)</i>: 
      The name of a resource, such as a supplemental PDF or text document (default is nothing).  The resource must be a part of the 
      present module or, if the "document" attribute has been specified, must be part of the target module.
    </li>
<li class="item">
<b>version</b> <i>(optional)</i>: 
      The version of the module or collection being linked to (default is the latest version of the module or collection).  Can refer 
      to the module you are on or, alternately, a separate module or collection if the "document" attribute has been specified.
    </li>
<li class="item">
<b>window</b> <i>(optional)</i>: 
      <i>Possible values:</i>
<div class="list"><ul class="bullet">
<li class="item">replace - The code will navigate to the reference URL in the same current window (default).</li>
<li class="item">new - The code will be navigate to the reference URL in a new window</li>
</ul></div>
</li>
</ul></div>
</li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a>, <a href="#foonote">foonote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#foonote">foonote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#entry">entry</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="cite-title"><h1 >Using the                                                           

&lt;cite-title&gt; tag                                                          

</h1></div>
      The <code class="codeline">cite-title</code> tag is used to explicitly define
      the title of a citation. The <a href="cite" >cite</a> element contains
      the full text of the citation, whereas the cite-title only contains the
      title of the citation.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;cite&gt;
  &lt;cite-title&gt;A Tale of Two Cities&lt;/cite-title&gt;
  by Charles Dickens
&lt;/cite&gt;
is a classic novel.
        </code></pre></div>
        <p class="para">Results in this display:</p>
<p class="para" id="container-para"><cite class="cite">
  <span class="cite-title"><i>A Tale of Two Cities</i></span>
  by Charles Dickens
</cite>
is a classic novel.
</p>
        
      </div>
        
<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="techdoc-para"&gt;
  You can read my latest article,
  &lt;cite-title pub-type="article"&gt;Writing 
  Technical Documentation&lt;/cite-title&gt; 
  in this month's 
  &lt;cite-title pub-type="booklet"&gt;Help 
  Files Quarterly&lt;/cite-title&gt;.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
<p class="para" id="techdoc-para">
  You can read my latest article,
  <span class="cite-title"> 
    "Writing Technical Documentation"
  </span> in this month's
  <span class="cite-title">
    <i>Help Files Quarterly</i></span>.
</p>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet">
<li class="item">
<b>pub-type</b> <i>(optional)</i>: 
      
      The type of publication cited. May be any of the following: "article", "book",
        "booklet", "conference", "inbook", "incollection", "inproceedings", "mastersthesis",
        "manual", "misc", "phdthesis", "proceedings", "techreport", "unpublished".
        </li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="media">media</a>, <a href="footnote">footnote</a>, <a href="link">link</a>, <a href="newline">newline</a>, <a href="space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="preformat">preformat</a>, <a href="para">para</a>, <a href="title">title</a>, <a href="label">label</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="link">link</a>, <a href="emphasis">emphasis</a>, <a href="term">term</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="quote">quote</a>, <a href="foreign">foreign</a>, <a href="footnote">footnote</a>, <a href="note">note</a>, <a href="item">item</a>, <a href="code">code</a>, <a href="caption">caption</a>, <a href="commentary">commentary</a>, <a href="meaning">meaning</a>, <a href="entry">entry</a>, <a href="audio">audio</a>, <a href="flash">flash</a>, <a href="video">video</a>, <a href="java-applet">java-applet</a>, <a href="image">image</a>, <a href="labview">labview</a>, <a href="download">download</a>
</div>

<div id="term"><h1 >Using the                                                           

&lt;term&gt; tag                                                          

</h1></div>
  The <code class="codeline">term</code> tag is used to mark a word or 
  phrase being defined. It can be used inside a 
        <a href="#definition">definition</a> tag or in regular text. Words marked 
  with the term tag appear in the index section of a collection PDF.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id='square-term'&gt;
  A &lt;term&gt;square&lt;/term&gt; is a rectangle 
  with sides of equal length.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p id="square-term" class="para">
      A <dfn class="term">square</dfn> is a rectangle with sides of equal length.                                                          

</p>
        
      </div>
        
<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id='square-wave-term'&gt;
  A &lt;term document="m0004"                                                          

target-id="sq"                                                          

window="new"&gt;square wave&lt;/term&gt; is 
  a periodic signal that alternates instantly 
  between two amplitudes.
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
<p class="para" id="square-wave-term">
  A <dfn class="term"><a href="#http://cnx.org/content/m0004/latest/#sq" target="_blank">square wave</a></dfn> is a 
  periodic signal that alternates instantly between two amplitudes.
</p>
         

<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet">
<li>
<i>Optional linking attributes (used to link to a term's source):</i><div id="cnx_eip_help_linking_attributes_list" class="list"><ul class="bullet">
<li class="item">
<b>url</b> <i>(optional)</i>: 
      A Web path being linked to.  Verify that the location is stable and will not change.  You cannot use the "url" attribute in 
      combination with the "document", "target-id", "resource", or "version" attributes.
    </li>
<li class="item">
<b>document</b> <i>(optional)</i>: 
      The id of the module or collection being linked to (default is the present module).
    </li>
<li class="item">
<b>target-id</b> <i>(optional)</i>: 
      The id of an element in a module or collection, such as a section or an image (default is the root element of the target module 
      or collection).  Can refer to an element in the present module or, alternately, an element on a separate module if the 
      "document" attribute has been specified.  You cannot use the "target-id" attribute in combination with the "resource" attribute.
    </li>
<li class="item">
<b>resource</b> <i>(optional)</i>: 
      The name of a resource, such as a supplemental PDF or text document (default is nothing).  The resource must be a part of the 
      present module or, if the "document" attribute has been specified, must be part of the target module.
    </li>
<li class="item">
<b>version</b> <i>(optional)</i>: 
      The version of the module or collection being linked to (default is the latest version of the module or collection).  Can refer 
      to the module you are on or, alternately, a separate module or collection if the "document" attribute has been specified.
    </li>
<li class="item">
<b>window</b> <i>(optional)</i>: 
      <i>Possible values:</i>
<div class="list"><ul class="bullet">
<li class="item">replace - The code will navigate to the reference URL in the same current window (default).</li>
<li class="item">new - The code will be navigate to the reference URL in a new window</li>
</ul></div>
</li>
</ul></div>
</li>
<li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li>
</ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#code">code</a>, <a href="#preformat">preformat</a>, <a href="#quote">quote</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#media">media</a>, <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#title">title</a>, <a href="#label">label</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#link">link</a>, <a href="#emphasis">emphasis</a>, <a href="#term">term</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#quote">quote</a>, <a href="#foreign">foreign</a>, <a href="#footnote">footnote</a>, <a href="#note">note</a>, <a href="#item">item</a>, <a href="#code">code</a>, <a href="#caption">caption</a>, <a href="#commentary">commentary</a>, <a href="#definition">definition</a>, <a href="#meaning">meaning</a>, <a href="#seealso">seealso</a>, <a href="#entry">entry</a>, <a href="#audio">audio</a>, <a href="#flash">flash</a>, <a href="#video">video</a>, <a href="#java-applet">java-applet</a>, <a href="#image">image</a>, <a href="#labview">labview</a>, <a href="#download">download</a>
</div>

<div id="title"><h1 >Using the                                                           

&lt;title&gt; tag                                                          

</h1></div>
  The <code class="codeline">title</code> tag is used to insert an optional label or 
  title for a CNXML object such as a <a href="#section">section</a>, 
        <a href="#list">list</a>, 
        <a href="#exercise">exercise</a>, <a href="#para">para</a>, or other elements where titles may be appropriate.
      <p id="additionalnote" class="para">
      Note: The <code class="codeline">title</code> element replaces the now-deprecated <code class="codeline">name</code> element beginning with CNXML 0.6.
      </p>

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;list id="groceries"&gt;
  &lt;title&gt;Grocery List&lt;/title&gt;
  &lt;item&gt;Milk&lt;/item&gt;
  &lt;item&gt;Eggs&lt;/item&gt;
  &lt;item&gt;Sugar&lt;/item&gt;
&lt;/list&gt; 
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div id="groceries" class="list">                                                          

<h2 class="list-header"><strong class="title">Grocery List</strong></h2>                                                          

<ul class="bullet">                                                          

<li class="item">Milk </li>                                                          
<li class="item">Eggs </li>                                                          
<li class="item">Sugar</li>                                                          

</ul>                                                          

</div>


<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;section id="intro"&gt;
  &lt;title&gt;An Introduction to CNXML&lt;/title&gt;
  &lt;para id="cnxml"&gt;
    &lt;title&gt;Part 1&lt;/title&gt;
    This paragraph presents a brief introduction 
    to a customized version of XML called CNXML.
  &lt;/section&gt; 
&lt;/section&gt; 
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<div class="section">                                                          

<h3 class="section-header">                                                          

<strong class="name">An Introduction to CNXML</strong>                                                          

</h3>                                                          

<div class="para">                                                          

<h3 class="para-header">                                                          

<strong class="name">Part 1</strong>                                                          

</h3>                                                          

<p class="para" id="cnxml">                                                          

This paragraph presents a brief introduction to a customized                                                           

version of XML called CNXML.                                                          

</p>                                                          

</div>                                                          

</div>


<h2 class="list-header">
<strong class="title">Attributes</strong>
</h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong>
</h2>
<div class="para" id="cnx_eip_help_children">
<a href="#code">code</a> (inline display only), <a href="#preformat">preformat</a> (inline display only), <a href="#quote">quote</a> (inline display only), <a href="#note">note</a> (inline display only), <a href="#list">list</a> (inline display only), <a href="#term">term</a>, <a href="#cite">cite</a>, <a href="#cite-title">cite-title</a>, <a href="#foreign">foreign</a>, <a href="#emphasis">emphasis</a>, <a href="#sub">sub</a>, <a href="#sup">sup</a>, <a href="#media">media</a>, <a href="#footnote">footnote</a>, <a href="#link">link</a>, <a href="#newline">newline</a>, <a href="#space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span>
</h2>
<div class="para" id="cnx_eip_help_parents">
<a href="#section">section</a>, <a href="#preformat">preformat</a>, <a href="#para">para</a>, <a href="#quote">quote</a>, <a href="#footnote">footnote</a>, <a href="#equation">equation</a>, <a href="#note">note</a>, <a href="#list">list</a>, <a href="#code">code</a>, <a href="#figure">figure</a>, <a href="#subfigure">subfigure</a>, <a href="#example">example</a>, <a href="#exercise">exercise</a>, <a href="#problem">problem</a>, <a href="#solution">solution</a>, <a href="#commentary">commentary</a>, <a href="#meaning">meaning</a>, <a href="#rule">rule</a>, <a href="#statement">statement</a>, <a href="#proof">proof</a>, <a href="#table">table</a>
</div>

<div id="label"><h1 >Using the                                                           

&lt;label&gt; tag                                                          

</h1></div>
      The <code class="codeline">label</code> tag is used to override the default label for CNXML elements that use
      labels, such as <a href="figure" >figure</a> and <a href="example" >example</a>.  This can be particularly helpful
      when translating content to other languages. The <code class="codeline">label</code> tag does not affect
      numbering; numbering is controlled by the parent tag's "type" attribute.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;figure id="fig1"&gt;
  &lt;label&gt;Figura&lt;/label&gt;
  &lt;media id="dogpic" alt="Perro sentado en la cama"&gt;
    &lt;image mime-type="image/jpeg" src="image1.jpg" /&gt;
  &lt;/media&gt;
  &lt;caption&gt;Este es mi perro Benny
    haciendo lo que hace mejor.&lt;/caption&gt;
&lt;/figure&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
<div class="figure" id="fig1"><table border="0" cellpadding="0" cellspacing="0" align="center" width="50%">
<caption class="figure-caption" align="bottom">
<strong class="cnx_label">Figura 1: </strong>Este es mi perro Benny
    haciendo lo que hace mejor.</caption>
<tbody><tr><td class="inner-figure"><span class="media" id="dogpic"><img src="image1.jpg" alt="Un perro sentado en una cama"></span></td></tr></tbody>
</table></div>


<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;exercise id="science-exercise"&gt;
  &lt;label&gt;Short Answer&lt;/label&gt;
  &lt;problem id="se-problem"&gt;
    &lt;para id="se-question"&gt;
      In your opinion, what is the single 
      greatest scientific accomplishment 
      of the 20th century?  Why?
    &lt;/para&gt;
  &lt;/problem&gt;
&lt;/exercise&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>
<div class="exercise" id="science-exercise">
<h3 class="exercise-header"><span class="cnx_label">Short Answer 1</span></h3>
<div class="problem" id="se-problem">
    <p class="para" id="se-question">
      In your opinion, what is the single greatest scientific 
      accomplishment of the 20th century?  Why?
    </p>
  </div>
</div>


<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(optional)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters, numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="media">media</a>, <a href="footnote">footnote</a>, <a href="link">link</a>, <a href="newline">newline</a>, <a href="space">space</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="section">section</a>, <a href="quote">quote</a>, <a href="equation">equation</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="item">item</a>, <a href="code">code</a>, <a href="figure">figure</a>, <a href="subfigure">subfigure</a>, <a href="example">example</a>, <a href="exercise">exercise</a>, <a href="problem">problem</a>, <a href="solution">solution</a>, <a href="commentary">commentary</a>, <a href="definition">definition</a>, <a href="seealso">seealso</a>, <a href="rule">rule</a>, <a href="statement">statement</a>, <a href="proof">proof</a>, <a href="table">table</a>
</div>

<div id="footnote"><h1 >Using the                                                           

&lt;footnote&gt; tag                                                          

</h1></div>
      The <code class="codeline">footnote</code> tag is used to generate a footnote on selected text.

<h2 class="example-header"><span class="cnx_label">Example</span></h2>
        <p class="para">This CNXML:</p>
<div class="code"><pre class="codeblock"><code>
&lt;para id="example-paragraph"&gt;
  Many people may not know that cheesecake
  is tart, not a cake. 
  &lt;footnote id="example-footnote"&gt; 
    Alan Davidson, Oxford Companion to Food,
    s.v. cheesecake: "Cheesecake, not a
    cake in the ordinary sense, is really a
    kind of tart."
  &lt;/footnote&gt;
&lt;/para&gt;
        </code></pre></div>
        <p class="para">Results in this display:</p>                                                          

<p class="para" id="example-paragraph">Many people may not know that cheesecake is tart, not a cake.                                                           

<a class="footnote-reference" href="#footnote1">1</a>                                                          

</p>                                                          

<div class="footnotes">                                                          

<h2 class="footnotes-header">Footnotes</h2>                                                          

<ol id="footnotes">                                                          

<li id="example-footnote">
<a name="footnote1"> </a> Alan Davidson, Oxford Companion to Food, s.v. cheesecake: "Cheesecake, not a cake in the ordinary sense, is really a kind of tart."</li>                                                          

</ol>                                                          

</div>
<h2 class="list-header">
<strong class="title">Attributes</strong></h2>
<ul class="bullet"><li class="item">
<b>id</b> <i>(required)</i>:                                                           

A unique identifier, whose value must begin with a letter and contain only letters,                                                           

numbers, hyphens, underscores, colons, and/or periods (no spaces).
        </li></ul>
</div>
      <h2 class="para-header">
<strong class="title">Children</strong></h2>
<div class="para" id="cnx_eip_help_children">
<a href="title">title</a> (one, optional), <a href="para">para</a>, <a href="term">term</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="foreign">foreign</a>, <a href="emphasis">emphasis</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="code">code</a>, <a href="preformat">preformat</a>, <a href="quote">quote</a>, <a href="note">note</a>, <a href="list">list</a>, <a href="media">media</a>, <a href="footnote">footnote</a>, <a href="link">link</a>, <a href="newline">newline</a>, <a href="space">space</a>, <a href="definition">definition</a>, <a href="example">example</a>, <a href="figure">figure</a>, <a href="table">table</a>, <a href="rule">rule</a>, <a href="equation">equation</a>, <a href="exercise">exercise</a>, Unicode text</div>
      <h2 class="para-header">
<span class="title">Parents</span></h2>
<div class="para" id="cnx_eip_help_parents">
<a href="preformat">preformat</a>, <a href="para">para</a>, <a href="title">title</a>, <a href="label">label</a>, <a href="cite">cite</a>, <a href="cite-title">cite-title</a>, <a href="link">link</a>, <a href="emphasis">emphasis</a>, <a href="term">term</a>, <a href="sub">sub</a>, <a href="sup">sup</a>, <a href="quote">quote</a>, <a href="foreign">foreign</a>, <a href="footnote">footnote</a>, <a href="note">note</a>, <a href="item">item</a>, <a href="code">code</a>, <a href="caption">caption</a>, <a href="commentary">commentary</a>, <a href="meaning">meaning</a>, <a href="entry">entry</a>
</div>