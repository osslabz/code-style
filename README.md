# code-style

The shared Java formatting profile for osslabz projects, in two forms: `osslabz-intellij.xml` is
an IntelliJ code scheme, `osslabz-java-style-eclipse.xml` an Eclipse formatter profile. Both are
named `osslabz` and agree on the settings that matter: four-space indent, a 210-column line width,
two blank lines before a method, and braces forced on every `if`, `for`, `while` and `do`.

## Using it

IntelliJ reads its file under Settings, Editor, Code Style, Java, then the gear menu, Import
Scheme, IntelliJ IDEA code style XML. Eclipse reads the other under Preferences, Java, Code Style,
Formatter, Import.

The Eclipse profile is also the format Spotless takes, so a Maven build can apply it without an
IDE:

```xml
<configuration>
    <java>
        <eclipse>
            <file>osslabz-java-style-eclipse.xml</file>
        </eclipse>
    </java>
</configuration>
```

## State

Unchanged since July 2023, and nothing uses it. No build in osslabz, peekaboot-org or codelabz-net
applies either file, and the one Spotless block that ever pointed at them is commented out. Import
it by hand or ignore it.
