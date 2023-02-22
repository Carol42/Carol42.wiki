I've just created two versions of the same file: the main page is the English version and the translation was the Portuguese one. To access each one I've put links to them inside a table and aligned it to the right so it doesn't take space from the main content.

<table align="right">
 <tr><td><a href="https://github.com/Carol42/Carol42/blob/main/README.md"><img src="https://github.com/Carol42/Carol42/blob/main/assets/us_flag.png?raw=true" alt="US flag" width="17px"> English</a></td></tr>
 <tr><td><a href="https://github.com/Carol42/Carol42/blob/main/README-pt-br.md"><img src="https://github.com/Carol42/Carol42/blob/main/assets/br_flag.png?raw=true" alt="Brazil flag" width="17px">  Português</a></td></tr>
</table>

```html
<table align="right">
   <tr>
      <td>
          <a href="https://github.com/Carol42/Carol42/blob/main/README.md">
              <img src="https://github.com/Carol42/Carol42/blob/main/assets/us_flag.png?raw=true" alt="US flag" width="17px"> English
          </a>
      </td>
   </tr>
   <tr>
      <td>
          <a href="https://github.com/Carol42/Carol42/blob/main/README-pt-br.md">
              <img src="https://github.com/Carol42/Carol42/blob/main/assets/br_flag.png?raw=true" alt="Brazil flag" width="17px">  Português
          </a>
      </td>
   </tr>
</table>
```