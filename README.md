# myapp

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Lab: Write your first Flutter app](https://flutter.dev/docs/get-started/codelab)
- [Cookbook: Useful Flutter samples](https://flutter.dev/docs/cookbook)

For help getting started with Flutter, view our
[online documentation](https://flutter.dev/docs), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

```
<xsl:stylesheet version="1.0"
    xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
    xmlns:fo="http://www.w3.org/1999/XSL/Format"
    xmlns:xalan="http://xml.apache.org/xalan"
    extension-element-prefixes="xalan">

  <xsl:template name="build-toc">
    <!-- Your existing for-each, plus an xsl:sort, writing <e> instead of the row -->
    <xsl:variable name="toc-rtf">
      <xsl:for-each select="ELEM[FIRST-COND] | ELEM[SECOND-COND]">
        <xsl:sort select="TITLE-XPATH" lang="en"/>

        <!-- your existing vars go here as now -->
        <xsl:variable name="title" select="TITLE-XPATH"/>
        <xsl:variable name="isPrimary" select="boolean(self::ELEM[FIRST-COND])"/>

        <e id="{@id}" title="{$title}">
          <xsl:choose>
            <xsl:when test="$isPrimary">
              <xsl:attribute name="type">p</xsl:attribute>
              <xsl:attribute name="seq">
                <xsl:number level="any" count="ELEM[FIRST-COND]"/>
              </xsl:attribute>
            </xsl:when>
            <xsl:otherwise>
              <xsl:attribute name="type">s</xsl:attribute>
              <!-- any second-selection-only vars, e.g. page -->
            </xsl:otherwise>
          </xsl:choose>
        </e>
      </xsl:for-each>
    </xsl:variable>
    <xsl:variable name="all" select="xalan:nodeset($toc-rtf)/e"/>

    <!-- Output loop: second-selection entries that sort before all first-selection entries -->
    <xsl:apply-templates mode="toc"
        select="$all[@type='s'][not(preceding-sibling::e[@type='p'])]"/>

    <!-- each first-selection entry in ToC order, followed by the
         second-selection entries placed after it -->
    <xsl:for-each select="$all[@type='p']">
      <xsl:sort select="@seq" data-type="number"/>
      <xsl:variable name="seq" select="number(@seq)"/>
      <xsl:apply-templates select="." mode="toc"/>
      <xsl:apply-templates mode="toc"
          select="$all[@type='s']
                      [preceding-sibling::e[@type='p'][@seq = $seq]]
                      [not(preceding-sibling::e[@type='p'][@seq &gt; $seq])]"/>
    </xsl:for-each>
  </xsl:template>

  <!-- Your table row, built from the attributes -->
  <xsl:template match="e" mode="toc">
    <fo:table-row>
      <fo:table-cell><fo:block><xsl:value-of select="@title"/></fo:block></fo:table-cell>
      <fo:table-cell><fo:block><fo:page-number-citation ref-id="{@id}"/></fo:block></fo:table-cell>
    </fo:table-row>
  </xsl:template>
</xsl:stylesheet>

```
