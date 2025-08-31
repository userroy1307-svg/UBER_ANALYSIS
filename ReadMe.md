# INTRODUCTION

This project utilizes a publicly available dataset from Kaggle, which captures detailed information on Uber rides booked in the Delhi NCR region during 2024-2025. The primary aim is to analyze fare trends across different timeframes—including weekdays, weekends, and festival days—to uncover patterns in pricing behavior. By exploring these variations, the project seeks to provide insights into how demand and pricing fluctuate in this dynamic urban transportation market.

# LIBRARIES USED

The initial data import and basic exploration are performed using Pandas, allowing for efficient data manipulation and summary statistics. To visualize top skills, highest-paying positions, median salary trends, and the most frequently mentioned skills, the project uses Matplotlib for flexible plotting and Seaborn for more advanced, customizable visualizations.

# QUESTIONS WE TEND TO ANSWER

Q1: What are the most popular modes of payment, the most frequent pickup and drop-off locations, and the most commonly used vehicle category?

Q2: How do booking trends for autos vary throughout the day over a 24-hour period on weekdays, weekends, and during festivals (e.g., Diwali)?

Q3: How does the fare for autos—the most frequently booked vehicle type—differ on weekdays, weekends, and festival days?

Q4: What are the cancellation trends by both drivers and customers over the year, and how do these trends vary for the most popular vehicle type?

# ANALYSIS

QUESTION:1

~~~ python
df_payment = df.groupby('Payment Method').size().reset_index(name='count').sort_values(by='count',ascending=False)
df_payment

sns.set_theme(style='ticks')
sns.barplot(data=df_payment,x='count',y='Payment Method',hue='Payment Method',palette='dark:b_r')
sns.despine()

plt.xlabel('Frequency of Mode of Payment')
plt.ylabel('Payment Method')
plt.title('Most Used/Frequent Mode of Payment')
plt.show()
~~~
![plot](images/output_1.png)

~~~ python
fig , ax = plt.subplots(1,2,figsize=(6,4))
plt.subplots_adjust(wspace=0.4, hspace=0.4)  

sns.set_theme(style='ticks')
sns.despine()

sns.barplot(data=df_pickup, x='Pickup Location', y='Frequency', hue='Pickup Location', palette='viridis',ax=ax[0])
ax[0].set_title("Top 5 Pickup Locations")
ax[0].set_ylabel("Frequency")
ax[0].set_xlabel("Pickup Location")
ax[0].set_ylim(0,1000)
ax[0].tick_params(axis='x', rotation=45) 

sns.barplot(data=df_drop, x='Drop Location', y='Frequency', hue='Drop Location', palette='viridis',ax=ax[1])
ax[1].set_title("Top 5 Drop Locations")
ax[1].set_ylabel("Frequency")
ax[1].set_xlabel("Drop Location")
ax[1].set_ylim(0,1000)
ax[1].tick_params(axis='x', rotation=45) 

for a in ax:  
    plt.setp(
        a.get_xticklabels(),
        rotation=45,
        ha='right',       
        rotation_mode='anchor' 
    )
plt.show()
plt.tight_layout()
~~~

![plot](images/output_2.png)
~~~ python
sns.set_theme(style='dark')
sns.despine()
ax = sns.barplot(data=df_vehicle_type,x='Vehicle Type',y='Popular',hue='Vehicle Type',palette='deep')

plt.xlabel('Vehicle Category')
plt.ylabel('Popularity (in numbers)')
plt.title('Most Popular Vehicle Category')
 
for label in ax.get_xticklabels():
    label.set_rotation(45)
    label.set_horizontalalignment('right')

plt.show()
~~~
![plot](images/output_3.png)

INSIGHTS: The most popular mode of payment for Uber rides in the Delhi NCR region is UPI, significantly outpacing other methods like cash or Uber Wallet. The most frequent pickup locations are Khandsa, Barakhamba Road, Saket, Badarpur, and Pragati Maidan, while the top drop-off spots include Ashram, Basai Dhankot, Lok Kalyan Marg, Cyber Hub, and Narsinghpur. In terms of vehicle preference, Auto is the most commonly used category, followed by Go Mini and Go Sedan, reflecting a strong inclination towards affordable and flexible ride options in the city.

QUESTION:2

~~~ python
# FILTERING FOR AUTOS IN THE VEHICLE TYPE COLUMN
df_auto = df[df['Vehicle Type']=='Auto'].copy()

# USING DATETIME TO CONVERT THE DATE FORMAT
df_auto['DateTime'] = pd.to_datetime(
    df_auto['Date'].dt.strftime('%Y-%m-%d') + ' ' + df_auto['Time'].dt.strftime('%H:%M:%S'),
    format='%Y-%m-%d %H:%M:%S'
)

# EXTRACTING THE HOUR,DAY,WEEKDAY AND WEEKNAME FROM THE DATE COLUMN
df_auto['Hour'] = df_auto['DateTime'].dt.hour       
df_auto['Day'] = df_auto['DateTime'].dt.day
df_auto['Weekday_Num'] = df_auto['DateTime'].dt.dayofweek  
df_auto['Weekday_Name'] = df_auto['DateTime'].dt.day_name()

# Weekday vs Weekend
df_auto['Day_Type'] = df_auto['Weekday_Num'].apply(lambda x: 'Weekend' if x >= 5 else 'Weekday')

# Mark Festival (example: Diwali on 2024-11-01)
diwali_date = "2024-11-01"
df_auto.loc[df_auto['Date'] == diwali_date, 'Day_Type'] = 'Festival'

#CREATING A DATAFRAME FOR THE TOTAL RIDES BOOKED GROUPED BY HOURS
rides_pattern = (
    df_auto.groupby(['Day_Type', 'Hour'])
      .size()
      .reset_index(name='Ride_Count')
)

rides_pattern.sort_values(by='Ride_Count',ascending=False).head(10)

# PLOTTING FOR THE DESIRED RESULT
import seaborn as sns
import matplotlib.pyplot as plt
import matplotlib.ticker as ticker

sns.set_theme(style='ticks')

plt.figure(figsize=(10,6))
sns.lineplot(data=rides_pattern, x='Hour', y='Ride_Count', hue='Day_Type',palette='dark', marker="o")

plt.title("Ridership Pattern by Hour (Weekday vs Weekend vs Festival)")
plt.xlabel("Hour of Day")
plt.ylabel("Number of Rides")
plt.gca().xaxis.set_major_locator(ticker.MultipleLocator(2))
plt.gca().yaxis.set_major_locator(ticker.MultipleLocator(250))
sns.despine()
plt.tight_layout()
plt.show()
~~~
![image](images/output_4.png)

INSIGHTS: Booking trends for autos show marked differences across weekdays, weekends, and festival days. On weekdays, ridership rises steadily from morning, peaking sharply between 6 PM and 9 PM, coinciding with evening commute hours. Weekend bookings show a moderate increase throughout the day, reaching their highest between 6 PM and 9 PM but with lower overall ride counts than weekdays. On festival days like Diwali, the number of rides remains very low and relatively flat across all hours, indicating a significant drop in ridership likely due to reduced demand or altered travel behaviors during special events

QUESTION:3

~~~ python
# CREATING DIFFERENT DATAFRAMES FOR WEEKEND,WEEKDAY AND FESTIVAL DAY

df_plot_weekday = (
    df_auto_cl[df_auto_cl['Day_Type'] == 'Weekday']   # filter first
      .groupby('Hour', as_index=False)['Booking Value']
      .mean()  
)

df_plot_weekend = (
    df_auto_cl[df_auto_cl['Day_Type'] == 'Weekend']   
       .groupby('Hour', as_index=False)['Booking Value']
       .mean()  
)

df_plot_festival = (
    df_auto_cl[df_auto_cl['Day_Type'] == 'Festival']   
       .groupby('Hour', as_index=False)['Booking Value']
       .mean()  
)

import matplotlib.ticker as ticker

fig , ax = plt.subplots(3,1,figsize=(8, 10))

sns.set_theme(style='dark')
sns.despine()

# TO PLOT FOR WEEKDAY

sns.lineplot(data=df_plot_weekday,x='Hour',y='Booking Value',ax=ax[0],legend=False,marker='o')
ax[0].set_xlabel('Hour of the day')
ax[0].set_ylabel('Avg Booking Value')
ax[0].set_ylim(0,1000)
ax[0].xaxis.set_major_locator(ticker.MultipleLocator(2))
ax[0].yaxis.set_major_locator(ticker.MultipleLocator(250))
ax[0].set_title('Trend of Auto Fares on Weekday')

# TO PLOT FOR WEEKEND

sns.lineplot(data=df_plot_weekend,x='Hour',y='Booking Value',ax=ax[1],legend=False,marker='o')
ax[1].set_xlabel('Hour of the day')
ax[1].set_ylabel('Avg Booking Value')
ax[1].set_ylim(0,1000)
ax[1].xaxis.set_major_locator(ticker.MultipleLocator(2))
ax[1].yaxis.set_major_locator(ticker.MultipleLocator(250))
ax[1].set_title('Trend of Auto Fares on Weekend')

# TO PLOT FOR FESTIVAL

sns.lineplot(data=df_plot_festival,x='Hour',y='Booking Value',ax=ax[2],legend=False,marker='o')
ax[2].set_xlabel('Hour of the day')
ax[2].set_ylabel('Avg Booking Value')
ax[2].set_ylim(0,1000)
ax[2].xaxis.set_major_locator(ticker.MultipleLocator(2))
ax[2].yaxis.set_major_locator(ticker.MultipleLocator(250))
ax[2].set_title('Trend of Auto Fares on Diwali')

plt.tight_layout()
~~~
![image](images/output_5.png)

CAUSTION : In the graph comparing average fares for weekdays and weekends, the sample sizes represent all available weekdays and weekends, whereas the festival data (Diwali) pertains to a single event. As a result, direct comparison with the festival may be inaccurate. To better illustrate fare trends, we can select a representative weekday and weekend and create corresponding hourly plots, providing a clearer, more balanced view of average fare fluctuations.

INSIGHTS: Auto fares show distinct patterns depending on the day type. On weekdays, average fares remain relatively stable throughout the day, hovering consistently around the same value with minimal fluctuations. On weekends, fares are slightly higher on average and show more pronounced short-term variations, especially during early morning hours and later in the evening. During festival days like Diwali, fare trends become much more volatile, with sharp spikes and dips across different hours, and some time slots reaching notably higher peaks compared to regular days, reflecting irregular demand and dynamic pricing during special events.

QUESTION:4

~~~ python
# CREATING A SEPARATE DATABASE WITH CANCELLED RIDE BY CUSTOMER OR DRIVER
df_filtered = df[
    (df['Booking Status'] == 'Cancelled by Driver') | 
    (df['Booking Status'] == 'Cancelled by Customer')
].copy()

# CREATING A DATAFRAME WITH MONTH WISE TOTAL CANCELLED RIDES
df_total_canc = (
    df_filtered
    .groupby(['Month_Num','Month', 'Booking Status'])
    .size()
    .reset_index(name='Count')
    .sort_values(by=['Month_Num'], ascending=[True])
)

total_ride_booked = len(df)
print(f" TOTAL RIDES BOOKED IN 24-25 = {total_ride_booked}")

df_total_canc['% Cancellation Rate'] = (df_total_canc['Count']/total_ride_booked) * 100 
df_total_canc['% Cancellation Rate'] = df_total_canc['% Cancellation Rate'].round(2) # ROUNDING OFF

# INSPECTING THE DATAFRAME
df_total_canc.sort_values(by='% Cancellation Rate',ascending=False).head()

import matplotlib.ticker as ticker  

sns.set_theme(style='ticks')

ax = sns.lineplot(data=df_total_canc,x='Month',y='% Cancellation Rate',hue='Booking Status',markers='o',palette='viridis')
plt.title('Cancellation Rate Spread Across Months')
plt.xlabel('Month')
plt.ylabel('Cancellation Rate')
plt.ylim(0,2)
plt.legend(title="Booking Status", fontsize=8, title_fontsize=9)
plt.gca().yaxis.set_major_locator(ticker.MultipleLocator(.25))

# TO ROTATE THE LABELS IN X-AXIS
for label in ax.get_xticklabels():
    label.set_rotation(45)
    label.set_horizontalalignment('right')


plt.tight_layout()
sns.despine(ax=ax)
plt.show()
~~~
![image](images/output_6.png)

~~~ python

# IN ORDER TO ANALYSE WELL WE WILL PICK THE TOP-3 VEHICLE CATEGORIES 
popular_vehicle_categories = df.groupby('Vehicle Type').size().reset_index(name='Popularity').sort_values(by='Popularity',ascending=False).head(3)

# CREATING TWO DF FOR CANCELLATION BY DRIVER AND BY CUSTOMER
df_top_veh_1 = df[
    (df['Vehicle Type'].isin(['Auto', 'Go Mini', 'Go Sedan'])) &
    (df['Booking Status'].isin(['Cancelled by Driver']))
].copy()

df_top_veh_2 = df[
    (df['Vehicle Type'].isin(['Auto', 'Go Mini', 'Go Sedan'])) &
    (df['Booking Status'].isin(['Cancelled by Customer']))
].copy()

# CREATING DF FOR PLOTTING

# FOR CANCELLATION BY DRIVER

df_plot_1 = (
    df_top_veh_1
      .groupby(['Month_Num', 'Month', 'Vehicle Type', 'Booking Status'])
      .size()
      .reset_index(name='Count')
      .sort_values(by=['Month_Num'], ascending=True)
)

# FOR CANCELLATION BY CUSTOMER

df_plot_2 = (
    df_top_veh_2
      .groupby(['Month_Num', 'Month', 'Vehicle Type', 'Booking Status'])
      .size()
      .reset_index(name='Count')
      .sort_values(by=['Month_Num'], ascending=True)
)

# CREATING NEW COLUMN OF % OF RIDES CANCELLED AND THEN ROUNDING OFF
df_plot_1['% of Cancellation'] = df_plot_1['Count']/total_ride_booked *100
df_plot_1['% of Cancellation'] = df_plot_1['% of Cancellation'].round(2)


df_plot_2['% of Cancellation'] = df_plot_2['Count']/total_ride_booked *100
df_plot_2['% of Cancellation'] = df_plot_2['% of Cancellation'].round(2)

from matplotlib.ticker import PercentFormatter
sns.set_theme(style='dark')

fig , ax = plt.subplots(2,1,figsize=(6,9))

# PLOTTING FOR CANCELLATION BY DRIVER
sns.lineplot(data=df_plot_1,x='Month',y='% of Cancellation',hue='Vehicle Type',marker='o',palette='dark',ax=ax[0])
ax[0].set_xlabel('Month')
ax[0].set_ylabel('Cancellation Rate')
ax[0].set_ylim(0,.5)
ax[0].yaxis.set_major_locator(ticker.MultipleLocator(.10))
ax[0].set_title('Monthly Cancellation Rates By Driver')
ax[0].yaxis.set_major_formatter(PercentFormatter(decimals=2))


# PLOTTING FOR CANCELLATION BY CUSTOMER
sns.set_theme(style='dark')
sns.lineplot(data=df_plot_2,x='Month',y='% of Cancellation',hue='Vehicle Type',marker='o',palette='dark',ax=ax[1])
ax[1].set_xlabel('Month')
ax[1].set_ylabel('Cancellation Rate')
ax[1].set_ylim(0,.5)
ax[1].yaxis.set_major_locator(ticker.MultipleLocator(.10))
ax[1].set_title('Monthly Cancellation Rates By Customer')
ax[1].yaxis.set_major_formatter(PercentFormatter(decimals=2))

# TO ROTATE LABELS IN THE X AXIS
for axis in ax:   
    for label in axis.get_xticklabels():
        label.set_rotation(45)
        label.set_horizontalalignment('right')

# TO ALTER THE SIZE OF LEGEND IN THE PLOT
for axis in ax:
    axis.legend(title="Booking Status", fontsize=8, title_fontsize=9)

sns.despine()
plt.tight_layout()
plt.show()
~~~
![image](images/output_7.png)


INSIGHTS: Cancellation rates throughout the year are consistently higher for drivers than for customers across all vehicle categories, with autos—the most popular vehicle type—experiencing the highest cancellation rates among both groups. For autos, driver cancellation rates hover around 0.35% to 0.40% monthly, while customer cancellations remain below 0.20%, both showing minor fluctuations but no drastic shifts during the year. Across the broader platform, driver-initiated cancellations are about twice as common as those from customers, and this pattern of higher driver cancellations holds true for Go Mini and Go Sedan as well, though their overall rates are lower than those for autos.

# KEY TAKEAWAYS FROM THE PROJECT

Auto bookings peak during weekday evenings, with lower ridership on weekends and minimal activity on festivals like Diwali. Auto fares stay stable on weekdays but fluctuate more on weekends and show sharp price spikes during festivals. Driver cancellations exceed customer cancellations year-round, with autos having the highest cancellation rates among vehicle types, though rates remain generally low. Overall, autos dominate the market with clear usage, pricing, and cancellation patterns that reflect typical commuter behavior and event-driven demand shifts. (Kindly have a look at the caution mentioned above)

