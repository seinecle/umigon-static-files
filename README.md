# Umigon runtime resources

The [resource tree](src/main/resources/net/clementlevallois/umigon/) contains three collections. Edit sentiment expressions in [lexicons](src/main/resources/net/clementlevallois/umigon/lexicons/), language and domain word lists in [stopwords](src/main/resources/net/clementlevallois/umigon/stopwords/), and translated explanations in [explanation/i18n](src/main/resources/net/clementlevallois/umigon/explanation/i18n/).

Set `-Dumigon.static.files.dir` or `UMIGON_STATIC_FILES_DIR` to the directory containing `src/main/resources/`. The JVM property takes precedence. Lexicon and explanation readers open files under that source layout. The stopwords reader also recognizes `target/classes/` and an unpacked resource root.

Keep the data editable independently of the Java consumers. Set `UMIGON_STATIC_FILES_DIR` to this checkout and run `mvn -pl :umigon-explain -am clean test` in [umigon-family](https://github.com/seinecle/umigon-family). This exercises the rule through classification and rendering. For stopword lists, run `mvn clean test` in [umigon-stopwords](https://github.com/seinecle/umigon-stopwords).
