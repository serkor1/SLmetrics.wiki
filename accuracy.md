|          |                 |
|----------|----------------:|
| accuracy | R Documentation |

## Accuracy

### Description

A S3 generic function for calculating the accuracy score of a
classification model. `accuracy()` handles the input as is - and
therefore there are no sanity checks. If the data contains NA, or
`length(x) != length(y)` you are left at the mercy of compiler.

#### Efficient evaluation

The canonical way of measuring the performance of a classification model
is to use the `accuracy.cmatrix()`-method. `accuracy.factor()` calls
`cmatrix()` internally, and for multiple measures there is significant
speed and memory efficiency gain in constructing the confusion matrix
first.

#### Defensive measures

As everything is based on pointers internally values as NA and out of
bounds values (`length(x) != length(y)`) the compiler does not know how
to react - this is undefined behaviour. And therefore it is not enough
to wrap your call in `try()` or `tryCatch()` to recover from sudden
errors. Your `R`-session *will* most likely just crash. A workaround is
to create a wrapper around `accuracy()` and any other evaluation metrics
you are planning to use, and do the sanity checks before it reaches
`accuracy()`.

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
<td><p>Arguments passed on to <code>accuracy.factor</code>,
<code>weighted.accuracy.factor</code>, <code>accuracy.cmatrix</code></p>
<dl>
<dt><code>actual,predicted</code></dt>
<dd>
<p>A pair of &lt;integer&gt; or &lt;factor&gt; vectors of length <code
class="reqn">n</code>, and <code class="reqn">k</code> levels.</p>
</dd>
<dt><code>w</code></dt>
<dd>
<p>A &lt;double&gt; vector of sample weights.</p>
</dd>
<dt><code>x</code></dt>
<dd>
<p>A confusion matrix created <code>cmatrix()</code>.</p>
</dd>
</dl></td>
</tr>
</tbody>
</table>

### Value

A \<double\>-value

### References

James, Gareth, et al. An introduction to statistical learning. Vol. 112.
No. 1. New York: springer, 2013.

Hastie, Trevor. "The elements of statistical learning: data mining,
inference, and prediction." (2009).

Pedregosa, Fabian, et al. "Scikit-learn: Machine learning in Python."
the Journal of machine Learning research 12 (2011): 2825-2830.

### See Also

Other Classification: `baccuracy()`, `brier.score()`, `ckappa()`,
`cmatrix()`, `cross.entropy()`, `dor()`, `fbeta()`, `fdr()`, `fer()`,
`fmi()`, `fpr()`, `hammingloss()`, `jaccard()`, `logloss()`, `mcc()`,
`nlr()`, `npv()`, `plr()`, `pr.curve()`, `precision()`, `recall()`,
`relative.entropy()`, `roc.curve()`, `shannon.entropy()`,
`specificity()`, `zerooneloss()`

Other Supervised Learning: `baccuracy()`, `brier.score()`, `ccc()`,
`ckappa()`, `cmatrix()`, `cross.entropy()`, `deviance.gamma()`,
`deviance.poisson()`, `deviance.tweedie()`, `dor()`, `fbeta()`, `fdr()`,
`fer()`, `fmi()`, `fpr()`, `hammingloss()`, `huberloss()`, `jaccard()`,
`logloss()`, `mae()`, `mape()`, `mcc()`, `mpe()`, `mse()`, `nlr()`,
`npv()`, `pinball()`, `plr()`, `pr.curve()`, `precision()`, `rae()`,
`recall()`, `relative.entropy()`, `rmse()`, `rmsle()`, `roc.curve()`,
`rrmse()`, `rrse()`, `rsq()`, `shannon.entropy()`, `smape()`,
`specificity()`, `zerooneloss()`

### Examples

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
