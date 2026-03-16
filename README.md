
Practical-2

Definition- This experiment involves building a predictive data mining model using IBM SPSS Modeler to identify customers who are likely to churn (cancel their telecom subscription). Historical customer data is used to train the model, and new customer data is used for prediction.
Outcomes-
•	 Learned to import telecom customer datasets into SPSS Modeler.
•	Learned to preprocess and filter customer records for modeling.
•	Learned to define input and target variables using the Type node.
•	Learned to build a CHAID decision tree churn prediction model.
•	Learned to apply the model on deployment data for prediction.
Required Tools- 
•	IBM SPSS Modeler
•	Telecom Modeling Dataset (telco x modeling data)
•	Telecom Deployment Dataset (telco x deployment data)

Working- The telecom datasets were imported into SPSS Modeler. Relevant records were selected and prepared for modeling. A CHAID decision tree model was built using historical data, and the trained model was applied to deployment data to predict customer churn.


Step-1;Start IBM SPSS Modeler and Create a New stream
IBM SPSS Modeler software was opened and a new stream was created to design the data mining workflow.
 

Step-2;Import and Examin(Preview) Telecom modleing dataset
The telecom modeling dataset was imported using the Excel Source Node from the Sources palette.
The Preview option was used to examine the dataset fields and sample records.
 
The dataset contains telecom customer details such as customer ID, gender, age, tariff plan, dropped calls, handset type, revenue variables, and churn status.

Step-3; Selecting a table from output pelette and insert a generated table

-From the output pelette , we added  a table node  connected to excel node
- Run the table node- scrolled the top of table outpot window and click “yes” value from data_ known coloumn.
- from Generate menu ,click Select node “ And”, insert Generated between Excel node and Table node.
- Edited the Generated Selected node, clicked the Annotations tab.
- Beside Name,Click Custom and type data known.
- Run the table node again.
-Closed the Table output window 

Step-3;  Define Data types and Roles using Type Node
    A type node was added to define variable roles;
 - Gender , Age , Tariff, Dropped calls, Handset- Input Variables
 - Churn- Target Variable
-Customer id and retention- None
Click on Ok to close the type dialog box.
Step-4; Built a CHAID Decision Tree Model
 From the Modeling Palette , added a CHAID node stream  connected to type node. 
-	Run the CHAID node.
-	A model nugget is generated, added downsream from the type node and linked to CHAID node.
-	Double clicked on model nugget and click on the viewer tab , scroll right to display the rrot of the tree.
-	

 

 Step-4; Import Telecom Deployment Dataset and Examine it
The telecom datset was imported using another Excel source Node.
And then use preview to examin the data.
 
 

Step-5; adding a table node and insert a generated Table
-Added a table node connected to Excel node 
- Run the table node
- scrolled the top of the window and click on “ yes” from the data known_ column
-From the Generate menu click select node “ And”, insert the Generated between excel and table node.
- Run the table node again.
 

Step-6 ; Insert a Type Node   and  insert a duplicated of nugget model( CHAID)  to the type node
 We inserted a type  with Generated and the role of every variable is input. Now made duplicate of model nugget (which we made earlier) and connect it with type node.
 

Step-7 ; Insert a Table node to model nugget and create a generated table
-	Added a table node to nugget and run the table 
-	Now scroll the datase select “Churned “ from $R churn and 0.948 from $RC churn.now from   generated menu  click on select node “ And” 
-	Click on ok
-	We edited the $RC churn data.
-	Run the table again.
-	Now we can see the expected data.
-	

Step-8 ; Added a filter node to filer the  data
- Added a Filter node and reomve(cut) the filter all the filer except data_known and $R churn and $RC churn.
- Click on OK
 











Step-9 ; Add a table node to see the filtered data
 

Step-10; Added a flat file from Export pelette
 - From the Export pelette we added the flat file
- Double clicked on the flat file and edit the name.
- Gave the name to the file “ Churn  data”.
- Now clicked on three dot and selected the location for the file
- Selected the location ‘ Desktop”
- Now click on ok
- We can see the file on desktop
 
 
Insights- Key Insights from the Churn Analysis
 Overall Churn Rate
•	Total customers analyzed: 31,769
•	46.31% customers churned
•	53.69% customers remained active
 Insight:
Almost half of the customers left the telecom company, indicating a high churn rate that requires retention strategies.
________________________________________
 Handset Type is the Most Important Factor
•	The first split in the CHAID tree is based on handset type.
•	This means handset model has the strongest influence on churn.
 Insight:
Different handset models show very different churn behaviors.
________________________________________
 Certain Handsets Have Extremely High Churn
For handsets ASAD90, CAS30, SOP10, SOP20:
•	94.83% customers churned
•	Only 5.17% remained active
 Insight:
Customers using these handset models are very likely to leave the service.
Possible reasons:
•	Outdated handset
•	Poor compatibility
•	Low service satisfaction
________________________________________
 Some Handsets Have Very Low Churn
For handsets ASAD170, CAS60, WC95:
•	95.38% customers remained active
•	Only 4.61% churned
 Insight:
Customers using these devices are highly loyal to the telecom service.
________________________________________
 Tariff Plan Influences Churn
For customers with certain handsets:
•	Play100 tariff plan shows the highest churn rate
•	Example node shows 85.94% churn rate
 Insight:
Some tariff plans may be too expensive or unattractive, leading customers to leave.
________________________________________
 Gender Differences in Churn
Within some tariff groups:
•	The model further splits customers by gender
•	This means male and female customers have different churn patterns
 Insight:
Customer behavior varies across demographics.
________________________________________

