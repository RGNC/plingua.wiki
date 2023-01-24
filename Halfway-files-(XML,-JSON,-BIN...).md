
# XML, JSON

> **Note**: These formats are not supposed to be human-readable, so expect no mercy 😃. If you plan to use them, good luck!

## General structure
```
cereal > file  
         ◦ header  
         ◦ version
                  ◦ psystem
                  ∗ objects
                  ∗ labels
                  ∗ features
                  ∗ strings
                  ∗ max multiplicity
                  ∗ model > id
                  ∗ semantics
                  ∗ structure
                           ⋆ charge
                           ⋆ label
                           ⋆ children > valuei > charge, label, children
                  ∗ multisets
                  ∗ rules
                           ⋆ left hand rule
                           ⋆ arrow
                           ⋆ right hand rule
                           ⋆ features
```


## Features

During the definition of the model we can add one of the key points *P-Lingua* 5.0 introduces: the use of **features**. To include a feature while defining the syntax of a rule, we just have to use the command `@ name(type)` at the end of the rule, just like in the following examples:

```pl5
[ u -> v ]’h @ sc(int_t);.
[ u -> v ]’h @ sc(int_t), name(string);
```

This will be translated as:

```xml
<features size="dynamic">
<value0>
<key>
<id>0</id>
</key>
<value>
<type>8</type>
<id>0</id>
</value>
</value0>
</features>
(...)
<features size="dynamic">
<value0>
(...)
<value>
<type>8</type>
<id>1</id>
</value>
</value0>
</features>
```

Note that every rule has, *per se*, one feature, which identifies the pattern it follows. In this particular case, this rule would have 2 features, being the second one the feature manually defined by the user.

## Semantics

```pl5
@model(example_model) = evolution, @1{communication};
```

becomes

```

```

# BIN