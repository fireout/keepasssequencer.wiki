# Advanced Configuration
## Introduction
WordSequencer configuration is [XML](https://en.wikipedia.org/wiki/XML) based.  The configuration is defined by different elements. The entire configuration is defined under the _PasswordSequenceConfiguration_ root element. Have a look at the end of this document to see a [sample](#sample).
### Element definitions
* wordList: a list of words (space separated) from which the sequencer is going to randomly pick word from.
* characterList: a list of characters (space separated, backslash escaped) from which the sequencer is going to randomly pick character from.
* Substitutions: a configuration representing possible character substitutions, from which the sequencer is going to replace the _replace_ attribute with the _with_ attribute.
  * SubstituteAny: a substitution that represent substituting any character from the _replace_ attribute.
  * SubstituteWhole: a substitution that represent substituting the extact characters from the _replace_ attribute.

## Default values
Default values are elements defining the default words, default characters and default substitutions for the defined sequence.  They are located directly under the _PasswordSequenceConfiguration_.
* DefaultWords: a wordList defining the default words for any non overrided word sequence item.
* DefaultCharacters: a characterList defining the default characters for any non overrided character sequence item.
* DefaultSubstitutions: a list of Substitutions to be apply depending on the _substitution_ percentage of each sequence item.

## Sequencing
Sequencing is defined within the _Sequence_ element, under the _PasswordSequenceConfiguration_.  Sequencing may contain word or characters.
* Word: represents one randomly selected word from wether the _DefaultWords_ or the _Words_ defined within itself. _Word_ have the following possible attributes:
  * probability: defines the probability that the word will be inserted. Values can be _always_|_never_|_0-100_. Most of the word should be setup as always, but if you want to have one extra word that only shows up half the generated passwords, you could specify 50.
  * capitalize: defines if the word will be generated _proper_ or between _0_ and _100_ percent of capital leters.
  * substitution: a percentage of changes that _DefaultSubstitutions_ or _Substitutions_ defined within itself applies.
  * Words: A specific word list for this sequence item.  If none are specified, _DefaultWords_ will be used
    * override: defines wether this word list replaces the _DefaultWords_ for this sequence (_true_), or if specified words are added to the default word list to select a random word from (_false_), for this sequence item only.
  * Substitutions: contains a list of new substutions, applicable for this sequence item only.
    * override: defines wether this substitution list replaces the _DefaultSubstitutions_ for this sequence (_true_), or if substitutions are added to possible subsitutions (_false_), this this sequence item only.
* Characters: represents one or more randomly selected characters.
  * probability: defines the probability that those characters will be inserted. Values can be _always_|_never_|_0-100_.
  * length: defines the maximum number of characters that can be inserted with this sequence item.
  * lengthStrength: defines wether the _length_ has to be fully respected (_full_) or how much of a chance (_0_-_100_) the total number of characters will reach _length_.
  * allowDuplicate: defines (if _length_ > 1) if selected characters should be unique, or are they allow to be repeated.
  * Characters: a character list specific for this sequence item
    * override: defines wether this character list replaces the _DefaultCharacters_ for this sequence (_true_), or if specified characters are added to the character list to select a random one from (_false_), for this sequence item only.

## <a name="sample"></a>Sample
```xml
<?xml version="1.0" encoding="utf-8" ?>
<PasswordSequenceConfiguration xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://quasivirtuel.com/PasswordSequenceConfiguration.xsd">
    <DefaultWords>
        Use Your Own Words Hand
    </DefaultWords>
    <DefaultCharacters>
        1 2 3 4 5 6 7 8 9 0 ! " / $ % ? * ( ) _ + | #
    </DefaultCharacters>
    <DefaultSubstitutions>
        <SubstituteWhole replace="here" with="H8"/>
        <SubstituteAny replace="aA" with="4"/>
    </DefaultSubstitutions>
    <Sequence>
        <Word capitalize="never" >
            <Substitutions override="true">
                <SubstituteAny replace="o" with="c" />
            </Substitutions>
        </Word>
        <Word probability="10" />
        <Word substitution="never" />
        <Characters>
            <Characters>
                { } [ ] &lt; &gt; _ - = +
            </Characters>
        </Characters>
    </Sequence>
</PasswordSequenceConfiguration>
```
You can also have a look at the XSD schema (link to be included at first master release)