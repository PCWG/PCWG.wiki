# Filtering using the GUI

to be completed...


# Filtering through XMLs

To apply filters to your data a simple filter node can be added to the configuration xml.

To filter timestamps when the shear exponent is above 0.2:
```xml
<Filter>
			<DataColumn>Shear Exponent</DataColumn>
			<FilterType>Above</FilterType>
			<Inclusive>0</Inclusive>
			<FilterValue>0.2</FilterValue>
			<Active>1</Active>
</Filter>
```

A filter can be applied that is a function of another data column.
The derivation is calculated in the form (A*COLUMN +B)^C
A, B and C are optional and default to 1,0 and 1 respectively.

For example, to apply the filter [Turbulence] > “WS_stddev/(0.75*WSmean+5.6)”:
```xml
<Filter>	
	<FilterType>Above</FilterType>
	<DataColumn>Hub Turbulence</DataColumn>
	<Inclusive>0</Inclusive>
	<Active>1</Active>			
	<FilterValue>
		<ColumnFactor>
			<ColumnName>Mast1_60m_StdDeviation</ColumnName>
			<A>1</A><B>0</B><C>-1</C>
		</ColumnFactor>	
		<ColumnFactor>
			<ColumnName>Mast1_60m_WindSpeed</ColumnName>
			<A>0.75</A><B>5.6</B><C>1</C>
		</ColumnFactor>	
	</FilterValue>	
</Filter>
```

Data can be excluded using OR and AND relationships.
For example, to filter timestamps when [Power] < 0 AND 14.5 < [Wind speed] <= 20 :

```xml
<Filter>			
	<Active>1</Active>
	<Relationship>
		<Conjunction>AND</Conjunction>
		<Clause>
			<DataColumn>Actual Power</DataColumn>
			<FilterType>Below</FilterType>
			<Inclusive>0</Inclusive>
			<FilterValue>0</FilterValue>					
		</Clause>
		<Clause>
			<DataColumn>Hub Wind Speed</DataColumn>
			<FilterType>Between</FilterType>
			<Inclusive>0</Inclusive>
			<FilterValue>14.5,20.000001</FilterValue>					
		</Clause>	
	</Relationship>
</Filter>
```	

Time of day filters can be applied. Anything after StartTime AND before EndTime is excluded.
The days of the week are entered and separated by commas. MONDAY = 1, Sunday = 7 	

```xml
		<TimeOfDayFilter>
			<StartTime>08:00</StartTime>
			<EndTime>21:00</EndTime>
			<DaysOfTheWeek>1,2,3,4,5</DaysOfTheWeek>
			<Months>9,10,11</Months>
			<Active>1</Active>
		</TimeOfDayFilter>
```