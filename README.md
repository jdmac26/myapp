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
<xsl:template name="build-toc">
  <!-- 1. Your existing for-each, sorted by title, building the node-set -->
  <xsl:variable name="toc-rtf">
    <xsl:for-each select="ELEM[FIRST-COND] | ELEM[SECOND-COND]">
      <xsl:sort select="TITLE-XPATH" lang="en"/>
      <!-- your existing vars here -->
      <e id="{@id}" title="{TITLE-XPATH}">
        <xsl:choose>
          <xsl:when test="self::ELEM[FIRST-COND]">
            <xsl:attribute name="type">p</xsl:attribute>
            <xsl:attribute name="seq">
              <xsl:number level="any" count="ELEM[FIRST-COND]"/>
            </xsl:attribute>
          </xsl:when>
          <xsl:otherwise>
            <xsl:attribute name="type">s</xsl:attribute>
          </xsl:otherwise>
        </xsl:choose>
      </e>
    </xsl:for-each>
  </xsl:variable>

  <!-- 2. One loop, sorted into final order, row written once -->
  <xsl:for-each select="xalan:nodeset($toc-rtf)/e">
    <!-- first-selection: own seq. second-selection: seq of the first-selection
         entry it follows (highest seq sorting before it alphabetically), or 0 -->
    <xsl:sort data-type="number" select="sum(
        self::e[@type='p']/@seq
      | self::e[@type='s']/preceding-sibling::e[@type='p']
          [not(current()/preceding-sibling::e[@type='p']/@seq &gt; @seq)]/@seq)"/>
    <xsl:sort select="@type"/>              <!-- 'p' before 's' in the same slot -->
    <xsl:sort select="@title" lang="en"/>   <!-- several 's' in one slot: alphabetical -->

    <fo:table-row>
      <fo:table-cell><fo:block><xsl:value-of select="@title"/></fo:block></fo:table-cell>
      <fo:table-cell><fo:block><fo:page-number-citation ref-id="{@id}"/></fo:block></fo:table-cell>
    </fo:table-row>
  </xsl:for-each>
</xsl:template>

```
