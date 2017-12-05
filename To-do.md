`What needs to be done with theme:`

`index.php -> app.js`
    `contains: header, footer comp calls`
    `props.children (aka the dynamic content)`
`-`
`header.php -> site_header.js`
    `contains: Links to pages etc. within app.`
    `Logo, home link`
`[---]`
`home.php -> site_home.js`
    `contains: portfolio list (latest 3?)`
    `blog list latest articles (in h2 link form)`
    `call to action button on first visible part leading to cf7...?`
    `about text`
`projects page -> projects.js`
    `List of projects`
    `(need to work on this more. need a solid design, api calls via acf & ctax not a problem)`
`about page -> page.js`
    `A single page, in this case about, can be used for other pages thanks to the current code.`
    `(try to solve bug with navigating between pages)`
`blog page -> blog.js`
    `List of blog posts with excerpts etc. (see current site)`
`[--- ---]`
`all lists should lead to single... content.`
`---`
`footer.php -> site_footer.js`
    `go to top link`
    `copyright, contact`
    `cf7?`