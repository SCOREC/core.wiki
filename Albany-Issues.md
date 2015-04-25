#Individual Issues

## Parameter Units

There was a question of whether values were using consistent
units. Brian has looked at this, it seems they are consistent.

## Convergence for "Null" Creep Model

I will coin the term Null Creep to refer to the current
creep model code with material parameters set such
that it should be mathematically equivalent to J2.
In this case, we would expect convergence rates to
be the same. Andrew has confirmed that they are not
(Null Creep converges linearly while J2 does not).

Further testing has confirmed that the Null Creep
model will converge quadratically when below the
yield strength and convergence becomes linear
above the yield strength.

In-depth debugging reveals that the output
of Null Creep and J2 diverge at the first
Jacobian computation where the yield condition
is crossed (f > 0).

## Convergence depends on Jacobian

We are assuming that the different convergence
rate is caused by the Jacobian values being different,
likewise we are assuming that Null Creep
and J2 do output the exact same residual.

This seems to be confirmed, residuals only diverge
and quadratic convergence is only lost after
the first Jacobian Creep model outputs diverge.

## Jacobian depends on automatic differentiation

Further we assume that the Jacobian is formed
entirely using the derivative values obtained
by code transformation of the model where every scalar is
replaced with an automatic differentiation type.

This has been totally confirmed.

## Specifics of automatic differentiation

The output fields "stress", "Fp", and "eqps"
are the model's contribution to the residual/Jacobian,
and divergence in the derivative values for
these fields causes convergence loss.
As mentioned above, this occurs when the yield
condition is reached, i.e. (f > epsilon).

### stress

The diagonal values of the output `stress` had
different derivatives.

### Fp

### eqps

In the eqps output, the J2 model showed zero
values and zero derivatives, while the Creep
model showed non-zero derivatives.
This seems to be because the J2 model programmers
were careful to prevent separate derivates
when using the LocalNonlinearSolver.
Specifically, in J2, `eqps = alpha = eqpsold(cell,pt) + sq23 * X[0]`,
and to prevent `alpha` from having derivatives,
`X[0]` needs to not have them.
In the Creep model, `alpha = eqpsold(cell,pt) + sq23 * dgam_plastic`,
and `dgam_plastic` has derivatives.
One less than elegant solution is simply
to strip the derivatives from alpha before
using it further.
This solution did result in identical `eqps`
zero derivatives, but is not sufficient
for convergence, `stress` and `Fp` must also be resolved.

## Performance sensitive to parameters

Currently varying material parameters can
greatly vary solution time. this will be
revisited once the Null Creep case is
resolved.

## Condition number sensitive to Essential BCs

There are parts of the problem definition
affecting linear system conditioning that
should not need to affect it.
Brian can elaborate.

## Left versus Right precoditioning

Andrew mentioned this actually matters.
Clarification is needed on why.

# Plan of Action

1. 04/23/2015 - it is suggested that we build a
very small mesh with Null Creep input
and print the first available values of the "F" vector
in its residual and Jacobian form, comparing
these values to the exact same experiment
run with J2 instead of Null Creep.
2. 04/25/2015 - extensive use of this simple 2x2x2
test case is revealing in detail where the
problems are.