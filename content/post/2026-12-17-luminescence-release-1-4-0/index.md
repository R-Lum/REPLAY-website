---
title: Luminescence Release 1.4.0
date: '2026-12-17'
categories:
  - 'Luminescence'
author: Marco Colombo
description: 'Luminescence version 1.4.0'
---

We are fast approaching Christmas and, like last year, our present to the
trapped-charge dating community is a new release of [Luminescence][lumi].
Here is **version 1.4.0**, coming 3 months after our [previous release][v131],
and bringing some major changes, especially under the hood. While we tried to
minimise the impact that those changes may have on existing workflows,
unfortunately it's likely that some small amendments should be done to your
scripts, [as already warned a couple of months ago][v131].
In total we closed 71 issues in 229 commits.

<!--more-->

## Streamlining of the S3 and S4 methods

In this release we worked on reducing the number of functions and methods
exported by the package. This is not flashy work, nor particularly exciting.
However, with `Luminescence` increasingly becoming a building block for
new add-on packages (more on that later), some clean up has become necessary.

As a very quick refresher, in standard R some functions can be used on
different object classes. Such functions are called "generics", and for them
to work, each class has to provide a so-called "method" (that is, a
class-specific function) that implements the expected behaviour for objects
of that class. These can be either S3 methods (the simplest and oldest type
in R) or S4 methods (more complex, object-oriented). For reference, the `RLum`
family of objects uses the S4 approach, but in many cases `Luminescence`
also provides an S3 way to work with them.

For example, `names()` is one of the standard generic functions, and in base R
it can be applied to data frames, vectors, lists and so on. Also `Luminescence`
has supported this generic for its own `RLum` objects. However, the way it
was done contained a lot of duplicated code. See how several identical S3
methods were defined for each object type:

```R
 names.RLum.Data.Curve <- function(x, ...) names_RLum(x)
 names.RLum.Data.Image <- function(x, ...) names_RLum(x)
 names.RLum.Data.Spectrum <- function(x, ...) names_RLum(x)
 names.RLum.Analysis <- function(x, ...) names_RLum(x)
 names.RLum.Results <- function(x, ...) names_RLum(x)
```

This means that whenever `names()` is called on, say, an `RLum.Data.Curve`
object, behind the scenes we would be calling the corresponding `names_RLum()`
method instead, which is where the actual implementation resided.

The initial thought was simply to make use of the inheritance relationship
between `RLum` objects to reduce those five constructs to just one:
```R
names.RLum <- function(x, ...) names_RLum(x)
```

However, it turns out that we could do even better. In fact `names_RLum()` is
also a generic function (albeit `Luminescence`-specific), and each class
implemented its own specific method for it.
This means that the existing approach used S3 to dispatch to a (non-standard)
generic S4 function, which then would have to dispatch to the specific class
method. But why do all that when we could just implement the standard `names()`
directly in S4?

In the end, we had to write just three methods: one for `RLum.Analysis`, one
for `RLum.Results` and one for `RLum.Data` (which is enough to work on its
derived subclasses). Having done that, we could then remove all five S3
methods, as well as the non-standard `names_RLum()`. Moreover, the documentation
could be shared too, avoiding further cases of duplicated content.

As documented in [issue 1694][i1694], we did the same for a number of other S3
generics as well: `dim()`, `hist()`, `length()`, `summary()`, and a few more.
Overall, this was an opportunity of cleaning up a lot of code while actually
extending the functionality: indeed, some methods were implemented only for
some classes, and when possible we extended their availability.

The only potential breaking change is that `names_RLum()` and `length_RLum()`
have been removed. We think it very unlikely that this should cause any
problem, as these functions were never used in any of the existing packages
that build upon `Luminescence`. In any case the fix is simply to replace
those functions by `names()` and `length()`, respectively.

## Even more work on generics and methods

This technical work continued in more invasive way, as it touched two important
functions for plotting and merging data, `plot_RLum()` and `merge_RLum()`.

These two functions acted like generics, but formally they were not. They
simply contained a hardcoded dispatcher that, according to the type of object
passed to it, would decide which specific function to call. So, for example,
if `plot_RLum()` was called with an `RLum.Analysis` object, then
`plot_RLum.Analysis()` would be used.

However, what would happen if a new package decided to extend the `RLum()`
class of object and called `plot_RLum()` on it? Given the existing implementation,
it would either produce an error (as the provided class was unknown to the
`Luminescence` package) or it would be ignored. Neither seems a satisfactory
outcome.

Although this limitation was known, there had never been a need to change the
existing approach. However, with the start of the development of the new
[RLumImage package][rimage], this required reconsideration. Indeed, the
vision is to let `RLumImage` create objects that can fully and seamlessly
integrate in the `RLum` object family. This is an exciting development that
will bring our ability to analyse spatially-resolved data to the next level.

To lay the groundwork for this, we needed to transform the existing
`merge_RLum()` and `plot_RLum()` into real generics ([issue 1769][i1769] and
[issue 1775][i1775]). This would allow `RLumImage` to write its own version
of those functions to handle the type of objects it creates.

However, as mentioned above, to any generic there correspond a number of
methods, one for each class. To continue our example, we would need a method
that actually implements what was in `plot_RLum.Analysis()`. The decision
we made was to transform `plot_RLum.Analysis()` (and similar functions)
directly into a method, as that would result in the cleanest interface.

Nonetheless, this decision has also drawbacks: `plot_RLum.Analysis()` (alongside
the other specific plot and merge methods) can no longer be accessed directly,
but must be called via the generic. We know that this may cause some breakages,
as people may have gotten used to call the specific functions directly,
rather than `plot_RLum()` or `merge_RLum()`. Luckily the fix is again, just
to use these shorter names in your code.

## Support for the XLUM format

The [XLUM format][spec] is a data format for exchange and long-term
preservation of luminescence data. It's an XML-based data format inspired by
the XSYG format, but flexible enough to represent data produced by any reader
(Risø, Lexsyg, Daybreak, etc).

Launched in 2023 with a [paper in GChron][paper] and a [corresponding R][xlum]
and [Python packages][pyxlum], the project has been dormant since then, and no
adoption has taken place. We think that having such a data format adopted by
the community and by manufacturers would be an important step forward toward
the [FAIR guiding principles for digital resources][fair] (Findable, Accessible,
Interoperable and Reusable).

One of the goals for the last couple of months was to bring the XLUM format
back to the forefront. During this process we discovered and corrected a few
[imprecisions and gaps in the specification][changes], as well as in the R
implementation. The refreshed `xlum` package  is now more complete and is
finally [available on CRAN][xlum].

But the `xlum` package on itself is of little interest, as it can only
read and write XLUM files. What's more important is to allow operating in
scientifically-meaningful ways with data stored in XLUM format. This meant
integrating support for this format into `Luminescence`. With the 1.4.0 we
have made some initial steps toward this goal, in the form of two new
functions:

- `read_XLUM2R()` allows importing XLUM files into `RLum`-type objects, so
that they can be analysed ([issue 1710][i1710]). The function is currently in
alpha state, as it still needs to undergo further testing to ensure correctness
for all inputs.

- `write_RLum2XLUM()` is a generic function that allows exporting `RLum` objects
to XLUM files ([issue 1828][i1828]). For reasons related to package dependencies,
no methods for this generic are implemented in `Luminescence`, but they will
be provided by a future release of the `xlum` package.

It's clear that there's still some work to be done from our end. As we gain
more experience with converting from and to XLUM, it is likely that we'll
discover new weaknesses in the implementation, so for the moment this work
should be considered experimental. However, we are confident that past this
initial phase, we will have a reliable and valuable data interchange format.

## Small improvements to `read_BIN2R()` and `read_XSYG2R()`

One potentially breaking change concerns the default value for the
`fastForward` argument of `read_BIN2R()` and `read_XSYG2R()`, which was
changed from `FALSE` to `TRUE`. We believe that this is what people use
the most, as it produces an `RLum.Analysis` object that can be analysed
directly. If you already specified explicitly a value for the `fastForward`
argument, then you will not notice any difference from before. However, if for
any reason you relied on the previous default and wanted to operate with the
list objects that it returned, then you may be affected.

While using `read_BIN2R()`, Annette Kadereit noticed that if the `position`
argument was specified but not all the positions provided in the argument were
actually present in the file, then all curves were returned instead of only
those matching the existing positions. Now `position` is always respected,
even when no positions match, in which case an empty object is returned
([issue 1784][i1784]).

Moreover, Annette Kadereit also discovered that the `keep.empty` and
`fastForward` arguments were not respected when an empty object was produced,
and a `Risoe.BINfileData` object instead of an `RLum.Analysis` object was
returned, independently of the settings used. This was not the intended
behaviour, but it happened because the function took a special path when
dealing with an empty object, and those function arguments were not evaluated.
Now an empty result is handled consistently with a regular import: with
`keep.empty = FALSE` it returns `NULL`, and with `fastForward = TRUE` it
returns a list with an empty `RLum.Analysis` object ([issue 1792][i1792]).

Quite surprisingly, we discovered that `read_BIN2R()` could enter an infinite
loop if a field in the BIN file declared to have 0 size. This is not something
that should ever occur, but it did on a file whose records were patched
together manually ([issue 1759][i1759]).

The work on XLUM made us look at the implementation of `read_XSYG2R()` with
more attention than usual. This revealed that the function could crash on
XSYG files that have empty nodes (for example, no `<Curve>` node), which is
unlikely to happen with files generated by the Lexsyg readers, but may
accidentally happen if files are processed directly at the XML level. Given
that the XSYG format doesn't have an official schema to validate against
(one more reason why XLUM is at an advantage), we had to amend our code to
deal with these cases ([issues 1818][i1818], [1821][i1821], [1825][i1825]).

Another small correction in `read_XSYG2R()` concerned the `auto_linearity_correction`
argument, which was not supported when the function was called on a list
of files. The reason is that when a list input is provided, this function
(and many others in `Luminescence`) calls itself on each of the list elements
(we name this a self-call) before merging the results and returning them. When
the self-call is initiated, all original function arguments need to passed to
it, but this didn't occur for `auto_linearity_correction`, so the setting was
effectively ignored in those cases ([issue 1812][i1812]).

## Other changes

Although this release has been mostly dedicated to behind the scenes work,
some small visual improvements have occurred. For example, `plot_DoseResponseCurve()`
tries harder to find correct axis limits, so that plot elements are not
unnecessarily cut off. The following images show a before and after comparison
on artificial data ([issues 1887][i1887] and [1890][i1890]).

![issue_1887](issue_1887.png "Better x-axis limits for plot_DoseResponseCurve()")
![issue_1890](issue_1890.png "Better y-axis limits for plot_DoseResponseCurve()")

As usual, we have worked hard to find cases where missing input validation
would lead to crashes. Guided by the insights from the [CBTF (Caught by the
Fuzz!) package][cbtf], we have fixed a number of them, and sometimes spotted
other little bugs along the way. The fuzzing work, which we started about two
years ago in [issue 439][i439] and [already discussed here][fuzz], has now
reached a point where it's no longer worth actively pursuing. Overall we
fixed 67 issues, each of them reporting multiple cases of crashes, for a
total of over 330 failures discovered and fixed (the actual number is quite
a bit larger, as single cases identified by `CBTF` didn't receive their
own issue), about 20 of which were done in this release cycle.

## Faster testing

A recurring theme in the REPLAY project is extending the amount of tests we
have and improving the testing infrastructure of `Luminescence`. Also during
this release cycle we made progress on this front.

First of all, we managed to speed up running the entire test suite. Since we
can run tests in parallel, it is better to start from the slowest tests so
that all parallel cores are fully used. This avoids having a slow test running
at the end on a single core, while all other cores have already completed their
tasks.

Luckily, this is easily done. It's enough to list the names of the slow test
in an appropriate field of the `DESCRIPTION` file, and the rest is automatically
taken care of:
```
Config/testthat/start-first: calc_Huntley2006, calc_MinDose, fit_DoseResponseCurve, plot_DetPlot
```

A second improvement relates to coverage testing. The coverage workflow now
calls `covr::package_coverage()` with argument `allow_failures = TRUE`, so
that random failures in the tests (which unfortunately occur quite often lately)
don't cause the entire run to fail. Given that the workflow is designed to
measure our coverage (which we aim to keep at 100%), it doesn't matter that
some of our tests may have not run to completion as expected, as this is
guaranteed by our main testing workflow.

However, the issue of random failing tests is a problem in general, as they
slow down progress. This is particularly the case when a number of code changes
need to be done in a specific order, and having to wait until a good run occurs
is frustrating. This was exacerbated in November as GitHub was behaving more
erratically than usual, with some jobs taking up to an hour instead of the
usual 9 minutes. Those infrastructure problems have now disappeared, but tests
may still fail more often than what we've been used to, depending on which
specific machine they are run on.

In some sense, this pain is partially self-inflicted, as these random failures
occur in the numerical and graphical snapshots. While for numerical snapshots
we can remedy the problems by setting higher tolerances, no such control is
available for graphical snapshots. Therefore, whenever a slight numerical
discrepancy happens, this is recorded as a test failure, even though visually
there is no difference in the generated plots. However, this is not something
that we are willing to sacrifice, as correctness is one of our guiding
principles.

## Upcoming work

The next few months will be dedicated to testing and improving our support
for the XLUM format. One important steps is to make it possible to import and
export files in XLUM format via [RLumShiny][rshiny]. Moreover, we'll continue
supporting the development of `RLumImage`, as this may require additional
changes in both `Luminescence` and `xlum`.

[lumi]:   https://r-lum.github.io/Luminescence/
[v131]:   {{< ref "post/2026-09-18-luminescence-release-1-3-1/" >}}
[rimage]: https://github.com/R-Lum/RLumImage
[spec]:   https://r-lum.github.io/xlum_specification/specification/
[paper]:  https://doi.org/10.5194/gchron-5-271-2023
[xlum]:   https://CRAN.R-project.org/package=xlum
[pyxlum]: https://github.com/SteveGrehl/xlum-python
[fair]:   https://www.gofair.foundation/fair-principles
[changes]:https://r-lum.github.io/xlum_specification/changes/
[cbtf]:   https://CRAN.R-project.org/package=cbtf
[fuzz]:   {{< ref "post/2025-08-28-fuzzing-luminescence-to-improve-it/" >}}
[rshiny]: https://tzerk.github.io/RLumShiny/
[i439]:   https://github.com/R-Lum/Luminescence/issues/439
[i1694]:  https://github.com/R-Lum/Luminescence/issues/1694
[i1710]:  https://github.com/R-Lum/Luminescence/issues/1710
[i1759]:  https://github.com/R-Lum/Luminescence/issues/1759
[i1769]:  https://github.com/R-Lum/Luminescence/issues/1769
[i1775]:  https://github.com/R-Lum/Luminescence/issues/1775
[i1784]:  https://github.com/R-Lum/Luminescence/issues/1784
[i1792]:  https://github.com/R-Lum/Luminescence/issues/1792
[i1812]:  https://github.com/R-Lum/Luminescence/issues/1812
[i1813]:  https://github.com/R-Lum/Luminescence/issues/1813
[i1818]:  https://github.com/R-Lum/Luminescence/issues/1818
[i1821]:  https://github.com/R-Lum/Luminescence/issues/1821
[i1825]:  https://github.com/R-Lum/Luminescence/issues/1825
[i1828]:  https://github.com/R-Lum/Luminescence/issues/1828
[i1887]:  https://github.com/R-Lum/Luminescence/issues/1887
[i1890]:  https://github.com/R-Lum/Luminescence/issues/1890
