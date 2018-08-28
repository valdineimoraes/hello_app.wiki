# Chapter 1 - Rails Tutorial

## 1.1.1 Prerequisites
### Which website hosts the Ruby gem for Ruby on Rails? Hint: When in doubt, Google it.
>`https://rubygems.org/`

### What is the current version number of Rails?
>'5.2.1'

### As of this moment, how many total times has Ruby on Rails been downloaded?
>'25.381.846.597'

## Section 1.3.2 - Rails server

### According to the default Rails page, what is the version of Ruby on your system?
>'ruby 2.5.0p0 (2017-12-25 revision 61468) [x86_64-linux]'

### What is the version of Rails?
>'rails (5..2.1)'


## Section 1.3.4 - Hello, world!

### Change the content of the hello action in Listing 1.7 to read “hola, mundo!” instead of “hello, world!”.
> `def hello`
`> render html: "hola, mundo!"`
`> end`

### Show that Rails supports non-ASCII characters by including an inverted exclamation point, as in “¡Hola, mundo!” (Figure 1.16).19 To get a ¡ character on a Mac, you can use Option-1; otherwise, you can always copy-and-paste the character into your editor.
`> def hello
render html: "¡hola, mundo!"
end`

### By following the example of the hello action in Listing 1.7, add a second action called goodbye that renders the text “goodbye, world!”. Edit the routes file from Listing 1.9 so that the root route goes to goodbye instead of to hello (Figure 1.17).
`> def goodbye
render html: "goodbye to a world"
end`
> `root 'application#goodbye'`

## 1.5.3 Heroku deployment, step two
### By making the same change as in Section 1.3.4.1, arrange for your production app to display “hola, mundo!”.

`> def hola`
`> render html: "hola, mundo!"`
`> end`

> `routes`
> `root 'application#hola'`


### As in Section 1.3.4.1, arrange for the root route to display the result of the goodbye action. When deploying, confirm that you can omit master in the Git push, as in git push heroku.

> `routes`
> `root 'application#goodbye'`

## 1.5.4 Heroku commands
### Run heroku help to see a list of Heroku commands. What is the command to display logs for an app?
`> heroku logs`

### Use the command identified in the previous exercise to inspect the activity on your application. What was the most recent event? (This command is often useful when debugging production apps.)
`> heroku logs
 ›   Warning: heroku update available from 7.7.4 to 7.12.3
2018-08-28T19:08:46.920133+00:00 app[api]: Release v2 created by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:08:46.145479+00:00 app[api]: Initial release by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:08:46.920133+00:00 app[api]: Enable Logplex by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:08:46.145479+00:00 app[api]: Release v1 created by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:09:15.000000+00:00 app[api]: Build started by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:10:12.772584+00:00 app[api]: Release v3 created by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:10:12.772584+00:00 app[api]: Set LANG, RACK_ENV, RAILS_ENV, RAILS_LOG_TO_STDOUT, RAILS_SERVE_STATIC_FILES, SECRET_KEY_BASE config vars by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:10:14.701774+00:00 app[api]: Attach DATABASE (@ref:postgresql-animated-88431) by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:10:14.701774+00:00 app[api]: Release v4 created by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:10:20.618072+00:00 heroku[web.1]: Starting process with command `bin/rails server -p 25644 -e production`
2018-08-28T19:10:15.117966+00:00 app[api]: Deploy 0b94c65b by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:10:15.117966+00:00 app[api]: Release v5 created by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:10:15.143050+00:00 app[api]: Scaled to console@0:Free rake@0:Free web@1:Free worker@0:Free by user valdineimoraes@alunos.utfpr.edu.br
2018-08-28T19:10:19.000000+00:00 app[api]: Build succeeded
2018-08-28T19:10:30.071046+00:00 heroku[web.1]: State changed from starting to up`
