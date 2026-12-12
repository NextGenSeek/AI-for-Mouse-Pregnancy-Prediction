# AI for Mouse Pregnancy Prediction

### A practical example of machine learning in life sciences

**[Explore the full interactive analysis notebook](notebooks/Mouse_pregnancy.ipynb)**

You can read the entire analysis directly on GitHub, including the 
scientific explanations, figures and model results. No programming 
experience, software installation or code execution is required.

## Can we tell whether a mouse is pregnant simply by weighing it?

And, more importantly, how early in pregnancy can we do this reliably?

Pregnant mice generally gain weight during gestation, but so do young, growing mice. Age, baseline weight and natural biological variability can all influence changes in body weight. So how can we distinguish normal weight gain from pregnancy-associated weight gain?

In this project, I explore whether machine learning can help answer this question. Being able to predict pregnancy reliably could help researchers plan experiments, make better use of resources and potentially reduce unnecessary animal use.

## Who is this repository for?

This repository is intended for biologists, life scientists, animal technicians and anyone interested in how AI can be applied to real biological questions.

Machine learning can seem quite intimidating if you don't have a computational background. However, many of the decisions involved in developing a good predictive model actually require biological knowledge rather than programming expertise.

Using a real biological dataset, I take you through the different stages of a machine learning project and explain the reasoning behind the decisions I make along the way.

Some of the questions we will explore are:

- How do we turn a biological question into a machine learning problem?
- Which biological measurements might help us predict pregnancy?
- How do we account for natural biological variability?
- How do we know whether our model will work on mice it has never encountered before?
- Does a more complex machine learning model necessarily perform better?
- How can we turn computational results into something that researchers can actually use?

The focus is on understanding the analysis rather than learning how to write Python code. No extensive knowledge of programming or machine learning is required to follow the scientific reasoning.

## From biological data to pregnancy predictions

Before we can start training a machine learning model, we need to understand our data. This is a particularly important step when working with biological datasets, where measurements are rarely as straightforward as we would like them to be.

The analysis is divided into several stages:

1. Preparing and combining the mouse weight data.
2. Creating comparable weight trajectories for non-pregnant mice.
3. Exploring weight changes and other biological factors.
4. Deciding which measurements to use for pregnancy prediction.
5. Building a simple machine learning model.
6. Investigating whether alternative approaches improve predictions.
7. Optimising and comparing different models.
8. Creating practical pregnancy prediction reference tables.

Throughout the notebook, I explain not only what I am doing, but also why I am doing it.

![Percentage weight gain during pregnancy](figures/percentage_weight_gain.png)

## Which machine learning model works best?

I start with a relatively simple model, Logistic Regression, before investigating whether more complex algorithms can improve pregnancy prediction.

The following algorithms are compared:

- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- XGBoost

I also investigate whether including data from earlier stages of pregnancy improves predictions, or whether it is better to train a separate model for each embryonic timepoint.

An important part of this analysis is making sure that the models are tested on mice they have not seen during training. Otherwise, we might end up with a model that performs very well on our existing dataset but is much less useful when applied to new mice.

![Model performance](figures/model_performance_Separate.png)

## What did we learn?

- During early pregnancy, it is difficult to reliably distinguish pregnant from non-pregnant mice based on weight measurements.
- From E10.5 onwards, pregnancy prediction becomes considerably more reliable.
- SVM performs particularly well at E10.5 and E12.5 when models are trained separately for each timepoint.
- Our relatively simple Logistic Regression model performs surprisingly well, particularly when data from earlier timepoints are included in training.
- More complex machine learning models do not necessarily lead to better predictions.

Perhaps most importantly, choosing the best model is not simply about finding the one with the highest performance score. We also need to consider what an incorrect prediction means for the researcher and their experiment.

## Making AI useful for researchers

Imagine you have a 10-week-old mouse that weighed 21 g at mating and now weighs 25 g at E10.5. What do our results suggest about whether she is pregnant?

Ideally, a researcher or animal technician should not have to run a Python script every time they want to answer this question.

As a final step, I use the existing machine learning predictions to create preliminary reference tables for E10.5 and E12.5, based on three readily available measurements:

- Age at baseline.
- Weight at baseline.
- Weight at E10.5 or E12.5.

This illustrates how the results of a machine learning analysis can be translated into a resource that is accessible to people without a computational background.

## A note on the analysis

The notebook presents a simplified version of a more extensive analysis. During the development of this project, I performed additional data quality checks, statistical analyses and methodological comparisons.

I have deliberately left out some of these intermediate steps to keep the notebook accessible and focused on the main biological question and machine learning concepts.

## What should we be careful about?

Like many biological studies, this project has a relatively small dataset, particularly when considering the number of individual pregnant mice.

Some age and weight combinations are poorly represented, and multiple weight measurements originate from the same mice. In addition, the non-pregnant control trajectories were constructed from existing weight measurements.

The reference tables summarise and smooth existing model predictions. Some values are estimated for weight ranges where no direct observations were available. The percentages therefore should not be interpreted as the actual probability that a mouse is pregnant.

The results are promising, but further data collection and independent validation are needed before these tables can be used to guide animal management decisions.

## Beyond mouse pregnancy prediction

Although this project focuses on pregnancy prediction in mice, many of the challenges and decisions discussed throughout the notebook are relevant to other areas of biological research.

I hope this example helps demonstrate how machine learning can be used to address real biological questions, and how important biological knowledge is throughout the process — from understanding the data to interpreting the predictions.

### E10.5

![Pregnancy reference table E10.5](figures/Pregnancy_reference_E10.5.png)

### E12.5

![Pregnancy reference table E12.5](figures/Pregnancy_reference_E12.5.png)