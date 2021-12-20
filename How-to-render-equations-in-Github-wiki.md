Unfortunately Github pages/wiki does not allow you to render latex natively. Instead, the equations will be rendered as images and embedded with html (or markdown). This can be used to create variables, inline equations, or standalone equations. [This hack](https://gist.github.com/a-rodin/fef3f543412d6e1ec5b6cf55bf197d7b) was discovered by `@a-rodin` and developed by the commmunity.

Anywhere you want an equation/variable, you can add an image in html or markdown:

- html: `<img src="https://render.githubusercontent.com/render/math?math={url_encoded_latex_math}">`
- markdown: `![alt text](https://render.githubusercontent.com/render/math?math={url_encoded_latex_math})`

where `{url_encoded_latex_math}` is the (html or markdown-rendered) version of the latex equation you are adding. So if I wanted to render the equation **$e^{i \pi} = -1$**, I would write the url as:

`https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1` to give <img src="https://render.githubusercontent.com/render/math?math=e^{i \pi} = -1">

The equation I wanted to render the equation **$\int_a^b cos(\theta + \pi)$**, is a little more complicated since it has some special characters, e.g. `+` is an escape key and instead needs to be encoded as `%2B`. Here all spaces are encoded, too, as `%20`. HTML embedding doesn't always need these special encodings, but markdown does.

`<img src="https://render.githubusercontent.com/render/math?math=%24%5Cint_a%5Eb%20cos(%5Ctheta%20%2B%20%5Cpi)%20%5Cpartial%20%5Ctheta">` to give <img src="https://render.githubusercontent.com/render/math?math=%24%5Cint_a%5Eb%20cos(%5Ctheta%20%2B%20%5Cpi)%20%5Cpartial%20%5Ctheta">

The sizing and alignment can get a little funky with inline equations, but you can change the size by appending a \tiny... \huge to the front of the url like 

`<img src="https://render.githubusercontent.com/render/math?math=\tiny%0A%5Cint_a%5Eb%20cos(%5Ctheta%20%2B%20%5Cpi)%20%5Cpartial%20%5Ctheta">` which renders as <img src="https://render.githubusercontent.com/render/math?math=\tiny%0A%5Cint_a%5Eb%20cos(%5Ctheta%20%2B%20%5Cpi)%20%5Cpartial%20%5Ctheta">

Fortunately, you don't need to remember all the special character encodings. [This app converts](https://jsfiddle.net/8ndx694g/) an equation from latex into a github-embeddable url.