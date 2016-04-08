# Getting Started: First Argo Simulation Model
This basic example will help us cover the step-by-step process of creating a simple cost and profit model utilizing Argo’s interface and compare it with a very simplistic model that does not use simulation. We will also discuss how to interpret results of the Argo model and perform risk assessment.  The model is explained in-depth throughout this page, but you can follow along yourself using the basic simulation example model provided in [Basic Simulation Model - Business Operating Cost Model](https://github.com/boozallen/argo/wiki/examples/Basic Simulation Example - Business Operating Cost Model.xlsx). 

<div align="center"><img src="https://github.com/boozallen/argo/wiki/images/multiply-distributions.png"></div>

The business operating cost example is modeled on a mobile food truck business. The goal is to calculate monthly _Gross Profit_, which is the difference between _Revenue_ and _Total Operating Cost_. Total operating cost is defined as the sum of _Fixed Costs_ and _Variable Costs_. Revenue is defined as the product of the number of units sold and price per unit.

The monthly operating cost for this business includes:
* Fixed Costs
   * Labor
   * Car Payments
* Variable Costs
   * Gasoline
   * Cost of Units Sold

**Table of Contents**

## Introduction
The user-friendly Argo interface makes building a new simulation model very straightforward. You start by identifying all the variables necessary to calculate the final results. From these, you identify which variables are uncertain, and use the appropriate distribution function to calculate their uncertainty. Your final results will reflect these distributions and will allow you to use Argo to perform analysis.

Every model that involves risk assessment contains two types of variables: pre-determined variables and uncertain variables:
* **Pre-determined variables** refer to fixed values or functions of fixed values.  Monthly car payments, employee’s yearly salary (the sum of 12 monthly salaries), or a factory rent payment are examples of pre-determined variables.
* **Uncertain variables** are those variables that vary depending on internal or external factors. For instance, the price of gas on a given day, lending rates or quantity of a good demanded are all uncertain variables. Uncertain variables either takes on values according to well-known probability distributions or are functions of probability distributions and pre-determined variables. For instance, the price of gasoline could be modeled using a Triangular distribution with parameters of minimum price, most likely price and maximum price. Other uncertain variables are outputs of combinations of several distributions and/or pre-determined variables. For example, monthly cost of gasoline determined by the price of gasoline (modeled via a Triangular distribution) multiplied by a pre-determined number of gallons purchased.

