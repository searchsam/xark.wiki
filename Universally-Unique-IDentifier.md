### Universally Unique IDentifier

The UUID or Universal Unique Identifier is a unique hardware identifier per laptop. It is a string of 36 characters from "A" to "Z" (`A-Z`) and "0" to "9" (`0-9`) including `-`.

This sequence of characters consists of 5 sections:

1. First section: Composed of 8 characters `CADA4D11`.
2. Second section: Composed of 4 characters `F284`.
3. Third section: Composed of 4 characters `BAFC`.
4. Fourth section: Composed of 4 `DACE` characters.
5. Fifth section: Composed of 12 characters `B97DCD2DFFBB`.

Giving a total of 36 characters plus 4 hyphens `-` that separate each section.

The UUID is located in the `/home/.devkey` file directory:

```html
<input type="hidden" name="uuid" value="CADA4D11-F284-BAFC-DACE-B97DCD2DFFBB" />
```