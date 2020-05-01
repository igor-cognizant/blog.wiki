paginate Entry, Tag with infinite-scroll
Run the following command to import this file and generate entities, tests, and a UI.

jhipster import-jdl blog.jdl

You’ll be prompted to overwrite src/main/resources/**config/liquibase/master.xml**.  

blog.jh
```
entity Blog {
  name String required minlength(3),
  handle String required minlength(2)
}

entity Entry {
  title String required,
  content TextBlob required,
  date Instant required
}

entity Tag {
  name String required minlength(2)
}

relationship ManyToOne {
  Blog{user(login)} to User,
  Entry{blog(name)} to Blog
}

relationship ManyToMany {
  Entry{tag(name)} to Tag{entry}
}
```
