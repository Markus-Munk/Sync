## Chap 3
### 1 sample
In order to calculate the p_val and the t_obs, we can use the following numpy command:
![[Pasted image 20251209164156.png]]

where "popmean" is the value of the null hypothesis i.e. we test if $\bar{x}=\mu_{0}$ 
### 2 sample independent
Assuming independent we can use the command:

	stats.ttest_ind(dat1,dat2,equal_var=False)
Where dat1 dat2 are numpy data arrays, and the last argument specifies that the two datasets *do not* originate from populations where we *assume* the variances to be equal.

See page 167 for more 
### 2 sample dependent
When assuming two samples are dependent (i.e. same group tested twice or the like) we can either, compute the difference array $dat_{1}-dat_{2}$, and use one sample t-test or we can use the *paired t-test* method. This has the command 

	stats.ttest_rel(dat1,dat2)
see page 173
The two methods are **identical** the ttest_rel is simply an automated version.

If the null hypothesis is that the difference is some constant value, the 1-samp method doesnt change. If one whishes to use the ttest method you can simply shift the data by the mean and use the same method, such that it is centered atificially around zero.
### Power, samplesize
Power is defined as $1-\beta$ where $\beta$ is the probability of getting a type II error.
See page 181 for a way to calculate power. I uses equation 