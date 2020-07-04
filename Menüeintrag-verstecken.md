Wenn man die Menüeinträge auf bestimmte Views einschränken möchte, müssen hierfür die Metadaten der View gelöscht werden.
Dazu wird der `<layout>` Tag in der default.xml der View gelöscht.

````
<layout title="COM_PUBDB_TITLE_LIST_VIEW_PUBLICATIONLISTS" option="View">
    <message>
      <![CDATA[COM_PUBDB_TITLE_LIST_VIEW_PUBLICATIONLISTS_DESC]]>
    </message>
</layout>
`````
Pfad im Projekt:
components/com_pubdb/views/[view_name]/tmpl/default.xml

Pfad auf dem Server:
site/views/[view_name]/tmpl/default.xml