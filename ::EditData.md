[[Reference#wiki-Scoped-2|&lt;&lt; Global Scope (::)]]

This is a class ''you'' define for your extension's edittime data. You configure it to serialize to and deserialize from the [[::SerializedED]]. You can then use it as a high-level C++ object, a sort of proxy to the lower-level serialized editdata structure. Changes to the way the editdata structure is serialized mean you have to change your extension's [[::Extension::Version|Version]] number.
{| class="wikitable"
|-
| struct
! [[::EditData|EditData]]
| <nowiki>::Editdata</nowiki>
|-
! Signature
! Name
! Fully Qualified Name
|-
| ...
| [[...|...]]
| <nowiki>...</nowiki>
|}