Hello, and welcome to my Ruby Language Reference. I hope you will find something useful here.

Please note this is a work in progress.

# Why this document
In short, this is the document that I wish I could find when I began learning Ruby about 1.5 years ago for a hobby.

When I was learning Ruby, what documentation I found on the Internet included:
- Basic tutorials for programming beginners, outlining the language at basic and intermediate levels mostly
- Language "reference" documentation, although the ones I saw were incomplete and only covered basics
- API reference documentation, which does a pretty good job for the API but does not cover the language
- Online books on Ruby which are very wordy
- Technical guides to the internals of Ruby for the purposes of hacking Ruby itself, or writing C extensions
- The RubySpec Rspec test suite which tests the correctness of Ruby language implementation doubles as language reference quasi-documentation - personally I prefer language documentation in words, not code, so learning from this was not effective for me

I think that there is some philosophy in Ruby that you you're not supposed to master it all at once, you get by with what you know and gradually add to your knowledge bit by bit. However, I am sort of pedantic and hate to use a language I half-understand - this document is intended to provide the missing link, a clear and fairly comprehensive reference documentation for the Ruby language (as distinct from the API).

# Is this document for you?
Here's a quick outline of what this is all about.

In scope:
- The Ruby language
- Some parts of the Ruby core API - those elements that I thought were closely tied to the nature of the language such as Class, Object, Method, Proc, certain Kernel methods, etc.

Out of scope:
- Ruby core API which is mostly distinct from the language, such as String, Array, Number, IO-related, etc. Although, in some sense it's not really possible to make a clear separation here - for example, the behaviour of operators such as '+' is not defined by the language but by the classes, and the Ruby C API (in which the core and extension classes are written) has extra features compared to Ruby language, permitting behaviour that you wouldn't expect based on knowledge of the language.

Style of this document:
- Terse - this is minimalist language documentation, for people who already understand some broadly similar (e.g. object-oriented) programming languages and don't mind learning from a reference. Concepts common to other languages won't be explained in detail. Ruby concepts will be explained minimally with few supporting examples.
- Comprehensive - I've tried to include everything about the Ruby language here, hopefully it's a one-stop shop for language-related information.
- Informal - much more so than a true language reference document. No doubt this will unintentionally leave open some ambiguities, but as long as it gets you 95% of the way I'm happy.

# Who am I
I am a software developer (by training) with a strong understanding of Java and other similar languages, although I've spent most of the last 11 years working with SQL as a data analyst/engineer.

I wrote this document as a hobby, because it makes me happy. It's a contribution out of my spare time to the Ruby and general programming community, so please forgive any sloppy writing, incompleteness or other defects :)

# How was this information collected?
My main source of information is studying the MRI ruby source code.

# Which Ruby exactly?
MRI ruby 1.9.3-p547. A bit old now, I know, but should still relevant.