# class evaluation ( )

The class to predict the second stage regression models

---
---

## **Methods:**

* \_\_init__ (self)  

* predict ( )

---
---
## **Attributes:**

**direc** str

directory of the class

---
**monthly_st2_output_list_all_vars** list

list of stage two models outputs, seperated by month

---
**monthly_st2_output_dic_all_vars_df** dict

dictionary of stage two models outputs, seperated by month. key is the month, and value is the output df of that specific month

---
**pred_inputs** Pandas Dataframe

A Dataframe, that have to be contain of features that is used in stage one, that is going to be used to estimate the stage one and two models

---
**st2_predicted_month_list** list

List of the months that have stage two regression models

---
---
---