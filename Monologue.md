A monologue is just a comment, but it is called a monologue because it requires the use of the 'M' control character. A comment starts with "M#", ends with "#M", and can span multiple lines. Comments are discarded at the lexing stage, as they have no impact on program functionality.

### Example:
```
M# Single line comment #M

M#
Multi
line
comment
#M
```