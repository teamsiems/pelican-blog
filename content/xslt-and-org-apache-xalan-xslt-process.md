Title: XSLT and org.apache.xalan.xslt.Process
Date: 2009-07-08 16:06
Author: chris
Category: Personal
Tags: java, xalan, xslt
Slug: xslt-and-org-apache-xalan-xslt-process
Status: published
Wp-url: https://teamsiems.com/2009/07/xslt-and-org-apache-xalan-xslt-process/

<!-- wp:paragraph -->

I had to download and open the Xalan package from a mirror site at <a href="http://www.apache.org/dyn/closer.cgi/xml/xalan-j" id="zh7m" title="http://www.apache.org/dyn/closer.cgi/xml/xalan-j">http://www.apache.org/dyn/closer.cgi/xml/xalan-j</a>.

<!-- /wp:paragraph -->

<!-- wp:paragraph -->

I had to set the class path in DOS. I read <a href="http://java.sun.com/j2se/1.5.0/docs/tooldocs/windows/classpath.html" id="r4gz" title="http://java.sun.com/j2se/1.5.0/docs/tooldocs/windows/classpath.html">http://java.sun.com/j2se/1.5.0/docs/tooldocs/windows/classpath.html</a> to find the command.

<!-- /wp:paragraph -->

<!-- wp:preformatted -->

``` wp-block-preformatted
set CLASSPATH=C:\xalan-j_2_7_1\xalan.jar;C:\xalan-j_2_7_1\serializer.jar;C:\xalan-j_2_7_1\xml-apis.jar;C:\xalan-j_2_7_1\xercesImpl.jar
```

<!-- /wp:preformatted -->

<!-- wp:paragraph -->

You have to set each path you need and seperate them with semicolons (;). I read <a href="http://xml.apache.org/xalan-j/getstarted.html" id="lkg0" title="http://xml.apache.org/xalan-j/getstarted.html">http://xml.apache.org/xalan-j/getstarted.html</a> to find which .jar files I needed in the path. Then I dug through my computer to find them. Another note, the path needs to be set each time you run DOS.

<!-- /wp:paragraph -->

<!-- wp:paragraph -->

Finally, I was able to run the Hello World transform that I found at <a href="http://docstore.mik.ua/orelly/xml/xslt/ch02_02.htm" id="ay6x" title="http://docstore.mik.ua/orelly/xml/xslt/ch02_02.htm">http://docstore.mik.ua/orelly/xml/xslt/ch02_02.htm</a>.

<!-- /wp:paragraph -->

<!-- wp:paragraph -->

greeting.xml:

<!-- /wp:paragraph -->

<!-- wp:preformatted -->

``` wp-block-preformatted
<?xml version="1.0"?>
<greeting>
  Hello, World!
</greeting>
```

<!-- /wp:preformatted -->

<!-- wp:paragraph -->

greeting.xsl:

<!-- /wp:paragraph -->

<!-- wp:preformatted -->

``` wp-block-preformatted
<xsl:stylesheet
     xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
     version="1.0">
  <xsl:output method="html"/>

  <xsl:template match="/">
    <xsl:apply-templates select="greeting"/>
  </xsl:template>

  <xsl:template match="greeting">
    <html>
      <body>
        <h1>
          <xsl:value-of select="."/>
        </h1>
      </body>
    </html>
  </xsl:template>
</xsl:stylesheet>
```

<!-- /wp:preformatted -->

<!-- wp:paragraph -->

Use the command

<!-- /wp:paragraph -->

<!-- wp:preformatted -->

``` wp-block-preformatted
java org.apache.xalan.xslt.Process -in greeting.xml -xsl greeting.xsl -out greeting.html
```

<!-- /wp:preformatted -->

<!-- wp:paragraph -->

And it worked!

<!-- /wp:paragraph -->

<!-- wp:paragraph -->

greeting.html:

<!-- /wp:paragraph -->

<!-- wp:preformatted -->

``` wp-block-preformatted
<html>
<body>
<h1>
  Hello, World!
</h1>
</body>
</html>
```

<!-- /wp:preformatted -->
