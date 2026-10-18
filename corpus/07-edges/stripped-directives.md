# Stripped directives (content must remain) {#stripped-directives}

Per `aem_patterns.CONTEXTUALHELP_AVAILABILITY` and tab markers — blocks are removed; surrounding prose stays.

Paragraph before contextual help.

> [!CONTEXTUALHELP]
> id="corpus_golive_backlog"
> title="Go-live backlog"
> abstract="Track tasks before production cutover."

Paragraph after contextual help — **CORPUS_SENTINEL_AFTER_CONTEXTUALHELP**.

Tab UI is stripped but tab body text should remain:

>[!BEGINTABS]

>[!TAB Desktop]

Desktop tab instructions for CORPUS_SENTINEL_DESKTOP_TAB.

>[!TAB Mobile]

Mobile tab instructions for CORPUS_SENTINEL_MOBILE_TAB.

>[!ENDTABS]

Final paragraph **CORPUS_SENTINEL_AFTER_TABS**.
