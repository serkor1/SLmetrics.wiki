|                      |                 |
|----------------------|----------------:|
| accuracy {SLmetrics} | R Documentation |

## Accuracy

### Description

A S3 generic function for calculating the accuracy score of a
classification model. [`accuracy()`](../../SLmetrics/help/accuracy)
handles the input as is - and therefore there are no sanity checks. If
the data contains [NA](../../SLmetrics/help/NA), or
`length(x) != length(y)` you are left at the mercy of compiler.

#### Efficient evaluation

The canonical way of measuring the performance of a classification model
is to use the
[`accuracy.cmatrix()`](../../SLmetrics/help/accuracy.cmatrix)-method.
[`accuracy.factor()`](../../SLmetrics/help/accuracy.factor) calls
[`cmatrix()`](../../SLmetrics/help/cmatrix) internally, and for multiple
measures there is significant speed and memory efficiency gain in
constructing the confusion matrix first.

#### Defensive measures

As everything is based on pointers internally values as
[NA](../../SLmetrics/help/NA) and out of bounds values
(`length(x) != length(y)`) the compiler does not know how to react -
this is undefined behaviour. And therefore it is not enough to wrap your
call in `try()` or `tryCatch()` to recover from sudden errors. Your
`R`-session *will* most likely just crash. A workaround is to create a
wrapper around [`accuracy()`](../../SLmetrics/help/accuracy) and any
other evaluation metrics you are planning to use, and do the sanity
checks before it reaches [`accuracy()`](../../SLmetrics/help/accuracy).

### Usage

``` R
## Generic S3 method
## for Accuracy
accuracy(...)

## Generic S3 method
## for weighted Accuracy
weighted.accuracy(...)
```

### Arguments

<table role="presentation">
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<tbody>
<tr>
<td><code id="...">...</code></td>
<td><p>Arguments passed on to <a
href="../../SLmetrics/help/accuracy.factor"><code>accuracy.factor</code></a>,
<a
href="../../SLmetrics/help/weighted.accuracy.factor"><code>weighted.accuracy.factor</code></a>,
<a
href="../../SLmetrics/help/accuracy.cmatrix"><code>accuracy.cmatrix</code></a></p>
<dl>
<dt><code>actual,predicted</code></dt>
<dd>
<p>A pair of &lt;<a href="../../SLmetrics/help/integer">integer</a>&gt;
or &lt;<a href="../../SLmetrics/help/factor">factor</a>&gt; vectors of
<a href="../../SLmetrics/help/length">length</a> <code
class="reqn">n</code>, and <code class="reqn">k</code> levels.</p>
</dd>
<dt><code>w</code></dt>
<dd>
<p>A &lt;<a href="../../SLmetrics/help/double">double</a>&gt; vector of
sample weights.</p>
</dd>
<dt><code>x</code></dt>
<dd>
<p>A confusion matrix created <a
href="../../SLmetrics/help/cmatrix"><code>cmatrix()</code></a>.</p>
</dd>
</dl></td>
</tr>
</tbody>
</table>

### Value

A \<[double](../../SLmetrics/help/double)\>-value

### References

James, Gareth, et al. An introduction to statistical learning. Vol. 112.
No. 1. New York: springer, 2013.

Hastie, Trevor. "The elements of statistical learning: data mining,
inference, and prediction." (2009).

Pedregosa, Fabian, et al. "Scikit-learn: Machine learning in Python."
the Journal of machine Learning research 12 (2011): 2825-2830.

### See Also

Other Classification: [`baccuracy`](../../SLmetrics/help/baccuracy)`()`,
[`brier.score`](../../SLmetrics/help/brier.score)`()`,
[`ckappa`](../../SLmetrics/help/ckappa)`()`,
[`cmatrix`](../../SLmetrics/help/cmatrix)`()`,
[`cross.entropy`](../../SLmetrics/help/cross.entropy)`()`,
[`dor`](../../SLmetrics/help/dor)`()`,
[`fbeta`](../../SLmetrics/help/fbeta)`()`,
[`fdr`](../../SLmetrics/help/fdr)`()`,
[`fer`](../../SLmetrics/help/fer)`()`,
[`fmi`](../../SLmetrics/help/fmi)`()`,
[`fpr`](../../SLmetrics/help/fpr)`()`,
[`hammingloss`](../../SLmetrics/help/hammingloss)`()`,
[`jaccard`](../../SLmetrics/help/jaccard)`()`,
[`logloss`](../../SLmetrics/help/logloss)`()`,
[`mcc`](../../SLmetrics/help/mcc)`()`,
[`nlr`](../../SLmetrics/help/nlr)`()`,
[`npv`](../../SLmetrics/help/npv)`()`,
[`plr`](../../SLmetrics/help/plr)`()`,
[`pr.curve`](../../SLmetrics/help/pr.curve)`()`,
[`precision`](../../SLmetrics/help/precision)`()`,
[`recall`](../../SLmetrics/help/recall)`()`,
[`relative.entropy`](../../SLmetrics/help/relative.entropy)`()`,
[`roc.curve`](../../SLmetrics/help/roc.curve)`()`,
[`shannon.entropy`](../../SLmetrics/help/shannon.entropy)`()`,
[`specificity`](../../SLmetrics/help/specificity)`()`,
[`zerooneloss`](../../SLmetrics/help/zerooneloss)`()`

Other Supervised Learning:
[`baccuracy`](../../SLmetrics/help/baccuracy)`()`,
[`brier.score`](../../SLmetrics/help/brier.score)`()`,
[`ccc`](../../SLmetrics/help/ccc)`()`,
[`ckappa`](../../SLmetrics/help/ckappa)`()`,
[`cmatrix`](../../SLmetrics/help/cmatrix)`()`,
[`cross.entropy`](../../SLmetrics/help/cross.entropy)`()`,
[`deviance.gamma`](../../SLmetrics/help/deviance.gamma)`()`,
[`deviance.poisson`](../../SLmetrics/help/deviance.poisson)`()`,
[`deviance.tweedie`](../../SLmetrics/help/deviance.tweedie)`()`,
[`dor`](../../SLmetrics/help/dor)`()`,
[`fbeta`](../../SLmetrics/help/fbeta)`()`,
[`fdr`](../../SLmetrics/help/fdr)`()`,
[`fer`](../../SLmetrics/help/fer)`()`,
[`fmi`](../../SLmetrics/help/fmi)`()`,
[`fpr`](../../SLmetrics/help/fpr)`()`,
[`hammingloss`](../../SLmetrics/help/hammingloss)`()`,
[`huberloss`](../../SLmetrics/help/huberloss)`()`,
[`jaccard`](../../SLmetrics/help/jaccard)`()`,
[`logloss`](../../SLmetrics/help/logloss)`()`,
[`mae`](../../SLmetrics/help/mae)`()`,
[`mape`](../../SLmetrics/help/mape)`()`,
[`mcc`](../../SLmetrics/help/mcc)`()`,
[`mpe`](../../SLmetrics/help/mpe)`()`,
[`mse`](../../SLmetrics/help/mse)`()`,
[`nlr`](../../SLmetrics/help/nlr)`()`,
[`npv`](../../SLmetrics/help/npv)`()`,
[`pinball`](../../SLmetrics/help/pinball)`()`,
[`plr`](../../SLmetrics/help/plr)`()`,
[`pr.curve`](../../SLmetrics/help/pr.curve)`()`,
[`precision`](../../SLmetrics/help/precision)`()`,
[`rae`](../../SLmetrics/help/rae)`()`,
[`recall`](../../SLmetrics/help/recall)`()`,
[`relative.entropy`](../../SLmetrics/help/relative.entropy)`()`,
[`rmse`](../../SLmetrics/help/rmse)`()`,
[`rmsle`](../../SLmetrics/help/rmsle)`()`,
[`roc.curve`](../../SLmetrics/help/roc.curve)`()`,
[`rrmse`](../../SLmetrics/help/rrmse)`()`,
[`rrse`](../../SLmetrics/help/rrse)`()`,
[`rsq`](../../SLmetrics/help/rsq)`()`,
[`shannon.entropy`](../../SLmetrics/help/shannon.entropy)`()`,
[`smape`](../../SLmetrics/help/smape)`()`,
[`specificity`](../../SLmetrics/help/specificity)`()`,
[`zerooneloss`](../../SLmetrics/help/zerooneloss)`()`

### Examples

[Run examples](../Example/accuracy)

``` R
## Classes and
## seed
set.seed(1903)
classes <- c("Kebab", "Falafel")

## Generate actual
## and predicted classes
actual_classes <- factor(
    x = sample(x = classes, size = 10, replace = TRUE),
    levels = c("Kebab", "Falafel")
)

predicted_classes <- factor(
    x = sample(x = classes, size = 10, replace = TRUE),
    levels = c("Kebab", "Falafel")
)

## Evaluate performance
SLmetrics::accuracy(
   actual_classes, 
   predicted_classes
)
```

------------------------------------------------------------------------

<div style="text-align: center;">

\[Package *SLmetrics* version 0.3-4 [Index](00Index.html)\]

</div>
