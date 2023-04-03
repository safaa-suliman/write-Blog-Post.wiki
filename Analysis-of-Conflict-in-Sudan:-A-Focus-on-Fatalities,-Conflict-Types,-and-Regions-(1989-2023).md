#                                              Analysis of Conflict in Sudan: A Focus on Fatalities, Conflict Types, and Regions (1989-2023)
**Introduction:**                                                                     
Sudan has a long history of internal conflicts, with various armed groups fighting against the central government or against each other. These conflicts have led to widespread violence and human rights abuses, with civilians often being targeted. In this analysis, we will explore the patterns of violence against civilians in Sudan between 1989 and 2023. We will examine the types of events, regions where they occur, and the number of fatalities. The analysis will provide insights into the nature and scope of violence against civilians in Sudan and inform policymakers on potential interventions to reduce the impact of these conflicts on the population
My motivation to do this analysis is to gain a better understanding of the factors that have contributed to these conflicts and their impact on the people of Sudan. By analyzing the data, we can identify patterns and trends that may shed light on the root causes of the conflicts, and help policymakers and stakeholders in the region develop more effective strategies for addressing them. Additionally, understanding the scope and magnitude of the conflicts can also help raise awareness and support for humanitarian efforts to assist those affected by the violence.                                

**Problem statement:**                                                
The ongoing conflicts in Sudan have caused significant harm to its citizens, resulting in loss of life, displacement, and destruction of property. The aim of this analysis is to examine the trends and patterns of conflict-related fatalities in Sudan from 1989 to 2023, and identify the most affected regions and conflict types. This information can be useful for policymakers, humanitarian organizations, and other stakeholders to develop strategies and interventions aimed at reducing the impact of conflicts on Sudanese civilians.




**Methodology:**                                        
The methodology used in this analysis involved collecting 3 datasets related to conflicts in Sudan one of them from ACLED for conflicts from 1th January 19997 until 27th march 2023, the second one is also from ACLED, in the period from 2021- 2023. The last dataset from OCHA for conflicts from 1989-2021. The datasets were pre-processed, cleaned, and 2 of them (OCHA, and last 3 years ACLED data) merged into a single dataset. Exploratory data analysis was then conducted on the merged dataset and on ACLED dataset to identify patterns and insights related to conflict types, regions, and fatalities. The analysis involved using various Python libraries such as Pandas and Matplotlib to group the data, calculate summary statistics, and visualize the results using bar charts. The insights obtained from the analysis could be used to inform policymakers and stakeholders on the most affected regions and conflict types and help them make informed decisions on conflict resolution and peace building efforts.

**Analysis:**                 
In this analysis, I will present the results from a merged dataset that includes data from 1989 to 2023. Additionally, I will present the results from a separate dataset that covers the period from 1997 to 2023. The purpose of this approach is to validate the results and ensure the highest possible accuracy of the findings.
One of the primary questions I sought to answer was:                          

**"What is the number of fatalities by conflict type?"**                                              
Given the wide range of conflict types in the merged dataset, I decided to group them into two categories: those involving government and those not involving government. The results of this analysis are presented below.

![image](https://user-images.githubusercontent.com/120365359/229386287-15d27cc2-bf9c-451e-ac64-ed5c627e06da.png)

  As depicted in the above figure, the total number of fatalities in events involving government is over 60,000, which is twice the number of fatalities resulting from events not involving government, where the total number of fatalities is more than 30,000.
Then, I aimed to explore the top ten conflict events, so I delved deeper to identify the events and regions most affected by conflicts. And the results as follows:
 
![image](https://user-images.githubusercontent.com/120365359/229386322-1850a7e3-e08e-45ed-892e-9258c664649a.png)


![image](https://user-images.githubusercontent.com/120365359/229386342-3a7971f8-879c-4e1a-8a71-3c3a74685b33.png)


![image](https://user-images.githubusercontent.com/120365359/229386359-b7a2d261-7ec1-411f-be0f-16cb5f85fa1a.png)

 

 
From the above analysis, it is clear that Sudan has experienced a significant number of conflicts over the years. The involvement of the Sudan government in conflicts has resulted in the highest number of fatalities, which are almost 50,000. Additionally, the border region with Uganda, Chad, and Ethiopia has experienced relatively fewer fatalities.
When we looked at the data from 1997, we found that battles were the most common reason for fatalities which reported almost 50,000. Finally, when I explored the top ten conflict types causing deaths between 1989 and 2023, I found that the Sudan government was involved in almost 50,000 fatalities.

**The next question was, what top ten regions with the most conflicts in Sudan , before revolution and after revolution and the results was as follow.**    
 
![image](https://user-images.githubusercontent.com/120365359/229386382-5e57e870-9d2a-4926-a240-27d7e4b76102.png)

![image](https://user-images.githubusercontent.com/120365359/229386396-d74e6608-9194-41ae-984d-c2d08b584cb5.png)

![image](https://user-images.githubusercontent.com/120365359/229386434-ef530c4b-8f76-4228-85af-1654c05d9c49.png)

![image](https://user-images.githubusercontent.com/120365359/229386481-71514020-791a-460b-8fc5-1eb085579663.png)

![image](https://user-images.githubusercontent.com/120365359/229386492-7d1f9a39-d1ed-4323-8008-d5718b25fd95.png)

 
 

 
 

As we can see from the above figures, the region’s most affected by conflicts in Sudan using the merged dataset covering the period from 1989 to 2023; I found that the top three regions with the highest number of events were Khartoum, north and south Darfur. However, before the revolution we can notice that the top regions with the highest number of events were Darfur region.  After the 2018 revolution, the dynamics of conflict in Sudan have shifted to some extent. Analyzing the dataset from 2018 onwards, I found that the regions that has most number of events were Khartoum and North Darfur. These findings suggest that the nature and geography of conflicts in Sudan have undergone significant changes in recent years, with a shift towards central and other parts of the country such as Aljazirah, Kassala, Gedaref, Red Sea, and Khartoum, while Darfur and Kordofan continue to experience high levels of events.               

**The third question was number of fatalities by region:**                                                          
The bellow figure shows the number of fatalities by region in Sudan from 1989 to 2023. As we can see, the region with the highest number of fatalities is Upper Nile state with over 10,000 deaths, followed by Darfur (west, south and north) with almost 30,000 deaths. This clearly indicates that certain regions in Sudan have been significantly more affected by violence than others over the past few decades. Additionally, when we look at the number of fatalities by region after the 2018 revolution, we can see that the regions with the highest number of deaths remain Darfur, Southern Kordofan and Blue Nile.  However, the number of fatalities in these regions has decreased compared to the previous years. This suggests that although violence is still prevalent in these regions, there may be some improvements in the overall situation after the revolution.
 
![image](https://user-images.githubusercontent.com/120365359/229386541-32d957dc-6239-45ac-9936-8b9e5784d3dd.png)

![image](https://user-images.githubusercontent.com/120365359/229386570-bcd1148a-0026-4567-8f7b-4471ce28e20a.png)

![image](https://user-images.githubusercontent.com/120365359/229386578-db07b51d-d03f-4436-836f-a4540e2a7a42.png)

![image](https://user-images.githubusercontent.com/120365359/229386598-b37c1a5e-5cf3-4cd3-8b73-3f1c0d754494.png)


 
 

 

The time plot below provided a comprehensive overview of the distribution of fatalities in Sudan from 1997 to 2023 and from 1989 to 2023. The plot shows a fluctuating trend with a few peaks, indicating the occurrence of violent events that resulted in high numbers of fatalities. The highest peak was observed in the years 2003 and 2004, where the number of fatalities exceeded 10,000. The figure for the period before 2015 shows a rise in fatalities to more than 6,000 in the years leading up to 2013. Furthermore, the plot for the period from 1989 to 2023 shows that there were numerous fatalities in the years 1991 and 1992, as well as in 1997-1998, with almost 6,000 fatalities. Overall, the time plot offers a clear visualization of the distribution of fatalities over time and can provide valuable insights for policymakers and stakeholders in identifying trends and patterns in violent events against civilians in Sudan.
 
![image](https://user-images.githubusercontent.com/120365359/229386644-ce3dee3d-2673-4fd5-ab28-0f19d2123392.png)

![image](https://user-images.githubusercontent.com/120365359/229386654-9e8d583a-1df5-4c8f-a107-4a08a60fba7e.png)


 

**Conclusion:**                         
The analysis of conflict data in Sudan from 1989-2023 has provided some interesting insights. Firstly, it was found that conflicts related to the government were responsible for the majority of fatalities in the country. This information can be used to inform government policies and interventions aimed at reducing violence and promoting peace. Secondly, the analysis revealed the top 10 conflict types in the country, which can also be used to inform interventions and resource allocation. Finally, the top 10 regions with the most conflicts were identified, which can be used to target specific areas for intervention and conflict resolution efforts. Overall, this analysis provides valuable information for policymakers, researchers, and practitioners working to promote peace and reduce violence in Sudan and for further research and policy development to address the conflict and humanitarian crises in Sudan.
