#Scipy: Development of Numerical differentiation package
 
##Personal Information
 
 **NAME** : Maniteja Nandana 
 
 **Major** : Bachelors of Engineering (Hons.) Computer Science 
 
 **University** : Birla Institute of Technology and Sciences Pilani, Hyderabad
 
 **Current Year** : Sophomore (Third year)
 
 **Expected Graduation** : May 2016
 
 **Email**: maniteja.modesty067@gmail.com manitejanmt@gmail.com maniteja123@outlook.com
 
 **Github Nick** : [maniteja123](https://github.com/maniteja123)
 
 **Skype name** : maniteja067
 
 **Blog** : https://inspiremaniteja.wordpress.com/
 
 **Telephone** : +91-9912304125
 
 **Timezone** : Indian Standard Time ( GMT +5:30 )
 
 **Facebook** : [Maniteja Nandana](https://www.facebook.com/maniteja.MIT)
 
 **Twitter** : https://twitter.com/maniteja_nmt
 
 **LinkedIn** : https://www.linkedin.com/in/modestymaniteja

#Personal Biography

I am Maniteja, a third year computer science undergraduate currently in third year. The relevant coursework that I have done are linear algebra, probability and statistics, differential equations, computer graphics, machine learning, information retrieval and data mining. I have basic knowledge in image and signal processing.

##Project Proposal
 
**Proposal Title** : Scipy : Implement numerical differentiation package in Scipy

**Proposal Abstract** : 

Numerical derivative calculation methods are a set of core scientific numerical tools that are currently missing in SciPy. There has been discussion in [issue 2035](https://github.com/scipy/scipy/issues/2035) about the need for methods to be able to compute derivaives in Scipy. It would be a real privilege if I could work on this.

According to the comments made in them, as far as I can understand, I see that there are some ways to do derivatives on the computer with varying  generality and accuracy ([comment](https://github.com/scipy/scipy/issues/2035#issuecomment-23628615)) :

1.  1st order derivatives of special functions
2.  derivatives of univariate functions
3.  symbolic differentiation
4.  numerical derivatives - finite differences
5.  automatic or algorithmic differentiation

###Special functions
The first option is already done in functions like jv and jvp in scipy.special. 

###Symbolic Differentiation
I think everyone agreed that symbolic derivatives is out of scope of scipy. 

###Derivatives of univariates
I would like to know more about the univariate functions.

###Numeric Differentiation
Statsmodels and Numdifftools vary in aspects of speed and accuracy, in terms of approaches followed as mentioned in [comment](https://github.com/scipy/scipy/pull/2835#issuecomment-52372036)

####Statsmodels

Statistical applications of the complex-step method of numerical differentiation, Ridout, M.S.

Statsmodels used complex step derivatives, which are for first order derivatives and have only truncation error, no roundoff error since there is no subtraction.

Also the complex-step method is only for first order derivatives and needs that function is analytic, so that Cauchy-Riemann equations are valid. So, is it possible to differentiate any function with this ?

As much as my understanding from the discussions goes, the statsmodels implementation uses elegant broadcasting. 

####Numdifftools

The pdf attached in the github repository DERIVEST.pdf, also Richardson Extrapolation

Numdifftools uses adaptive step-size to calculate finite differences, but will suffer from dilemma to choose small step-size to reduce truncation error but at the same time avoid subtractive cancellation at too small values.


####API implementation

Issue of whether to use classes as in numdifftools or functions as in statsmodels came to the fore. 

Though I am not an expert in it, I would love to hear some suggestions on it.

###Algorithmic differentiation
Though at this point AD seems ahead of time, it is powerful in forward and reverse methods, moreover complex-step is somewhat similar to it. 

The packages ad and algopy use AD. Also, there were concerns with interfacing these methods with C/ Fortran functions. 

It needs to checked regarding pros and cons of implementing these methods in scipy.

##Project Timeline:

**TODO**