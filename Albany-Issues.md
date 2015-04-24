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

## Convergence depends on Jacobian

We are assuming that the different convergence
rate is caused by the Jacobian values being different,
likewise we are assuming that Null Creep
and J2 do output the exact same residual.
We need to confirm both of these: the Jacobian
being different and the residual being the same

## Jacobian depends on automatic differentiation

Further we assume that the Jacobian is formed
entirely using the derivative values obtained
by code transformation of the model where every scalar is
replaced with an automatic differentiation type.
this assumption will remain unless we get
all those derivatives to be the same and Jacobian
remains different.

## Specifics of automatic differentiation

Specifically, we think the "F" vector is
the source of values for both the residual
and the Jacobian, depending on the
code transformation applied.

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