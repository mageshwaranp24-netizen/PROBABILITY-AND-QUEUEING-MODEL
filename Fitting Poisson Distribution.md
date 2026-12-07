# EXP-2: Fitting Poisson Distribution

## Date :28-10-2026
## Name : MAGESHWARAN P
## Register Number :212225230161

# Aim :

To fit Poisson distribution for the arrival of objects per minute from the feeder.

# Software required :

Python and Visual components tool

# Theory:

The Poisson distribution is the discrete probability distribution of the number of events occurring in a given time period, given the average number of times the event occurs over that time period.

If λ is the mean, then the probability mass function of Poisson distribution is:

**P(X = x) = e⁻λ λˣ / x!**, where x = 0, 1, 2, ...

### Properties:

1. An event can occur any number of times during a time period.
2. Events occur independently.
3. The rate of occurrence is constant.
4. The probability of an event occurring is proportional to the length of the time period.

# Procedure :

1. Compute mean = Σfx / N, where N = Σf.
2. Calculate the expected frequencies from the probability mass function.

   P(X = x) = e⁻λ λˣ / x!

3. Calculate the expected frequencies using:

   N × P(X = x)

4. Calculate Chi-square:

   χ² = Σ (O - E)² / E

   Where O and E are observed and expected frequencies.

5. Test χ² at 1% level of significance and write the conclusion.

# Experiment :

Fitting Poisson distribution for the arrival of objects per minute from the feeder.

# Program :

```python
import numpy as np
import math
import scipy.stats

L = [int(i) for i in input().split()]

N = len(L)
M = max(L)

X = list()
f = list()

for i in range(M + 1):
    c = 0
    for j in range(N):
        if L[j] == i:
            c = c + 1

    f.append(c)
    X.append(i)

sf = np.sum(f)

p = list()

for i in range(M + 1):
    p.append(f[i] / sf)

mean = np.inner(X, p)

p = list()
E = list()
xi = list()

print("X P(X=x) Obs.Fr Exp.Fr xi")
print("--------------------------")

for x in range(M + 1):
    p.append(math.exp(-mean) * mean**x / math.factorial(x))
    E.append(p[x] * sf)
    xi.append((f[x] - E[x])**2 / E[x])

    print("%2.2f %2.3f %4.2f %3.2f %3.2f" %
          (x, p[x], f[x], E[x], xi[x]))

print("--------------------------")

cal_chi2_sq = np.sum(xi)

print("Calculated value of Chi square is %4.2f" % cal_chi2_sq)

table_chi2 = scipy.stats.chi2.ppf(1 - 0.01, df=M)

print("Table value of chi square at 1%% level is %4.2f" % table_chi2)

if cal_chi2_sq < table_chi2:
    print("The given data can be fitted in Poisson Distribution at 1% LOS")
else:
    print("The given data cannot be fitted in Poisson Distribution at 1% LOS")
```

# Output :


<img width="1130" height="377" alt="Screenshot 2026-12-07 155559" src="https://github.com/user-attachments/assets/0154b96d-7455-4210-9d70-8090c03d0fb1" />




# Results :

The Poisson distribution is fitted for the objects arriving from feeder per minute and the data is tested using Chi-square test.
