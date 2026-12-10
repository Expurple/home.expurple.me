+++
title = 'The More Dependencies, the Better'
tags = ["open source", "rust", "tech"]
date = 2026-12-10
lastmod = 2026-12-10
showToc = false
summary = "After stripping down the standard library, I radicalized even further."
+++

While discussing my previous banger ["A Big Standard Library Is Overkill"]({{<
ref "/posts/a-big-standard-library-is-overkill" >}}), I
[radicalized](https://www.reddit.com/r/rust/comments/1ukxbe3/a_big_standard_library_is_overkill/ov1kncp/)
even further:

> I disagree that the problem with dependencies is the number of packages or the
> depth of the tree. The problem is the overall volume of code. There's a great
> [article](https://wiki.alopex.li/LetsBeRealAboutDependencies) that discusses
> that.
>
> The Rust ecosystem is actually great at avoiding unnecessary code, as it
> heavily utilizes optional dependencies / feature flags. Having small separate
> packages is exactly what allows them to be optional and avoid being downloaded
> altogether.

This reminded me of a [similar
comment](https://www.reddit.com/r/programming/comments/1sjh53k/comment/oftxbwf/?context=3)
I already left elsewhere:

> Fair point about building a smaller, more focused alternative. That's why
> modularity is so important. Ideally, we should have small libraries that
> compose into flexible dependency trees that fit your use case. Rust does that
> very well, actually. Cargo has great support for optional dependencies, and an
> ecosystem that actually utilizes it. But then non-Rust people complain about
> pulling in 500 crates or whatever, even though that's actually less lines of
> code than in other ecosystems.

And another, [even older
one](https://www.reddit.com/r/rust/comments/1qjvdd9/comment/o12hn80/?context=3):

> That doesn't necessarily mean a dependency on 1000 separate providers. Many
> large projects are split into several crates for better modularity and compile
> times. In that case, I don't see the difference vs depending on a single
> monolith monster like Qt.
>
> Not to mention that some popular "third-party" crates like
> [`libc`](https://github.com/rust-lang/libc) and
> [`regex`](https://github.com/rust-lang/regex) are maintained by the same
> [`rust-lang`](https://github.com/rust-lang) org that maintains the compiler.
>
> It's all about modularity. And sometimes, about semver independence. A crate
> is a unit of code. Not a unit of governance.

I hope the main idea is clear. A large number of distinct dependencies doesn't
necessarily imply bloat or supply chain hell, and is even beneficial in many
ways. [^1]

We need to shift our "bloat" discussions towards the total lines of code. We
need to shift our "supply chain" discussions towards the number of distinct
maintainers we trust.

[^1]: On the maintainer side, it doesn't imply juggling separate repos either.
In fact, you'll often find me advocating for monorepos. But that's a separate
story.

---

## Discuss

- [{{< icon "reddit" >}}
  r/rust](https://www.reddit.com/r/rust/comments/1yhkmbk/the_more_dependencies_the_better_dmitrii/)
- [{{< icon "reddit" >}}
  r/programming](https://www.reddit.com/r/programming/comments/1yhkmp5/the_more_dependencies_the_better_dmitrii/)
