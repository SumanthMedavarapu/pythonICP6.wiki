In this module,we have done with feature scaling,k means clustering,PCA 
Here we have imported all modules and removed null values with mean and then given range 11,and checking kmeans inertia and plotted in graph  


![](https://github.com/SumanthMedavarapu/pythonICP6/blob/master/output/1.JPG)

Using elbow method ,we can find a good number of clusters with the K-Means algorithm.
 Screenshot is attached below showing plot.we can see in the  graph, no of clusters are 3.


![](https://github.com/SumanthMedavarapu/pythonICP6/blob/master/output/5.JPG)

![](https://github.com/SumanthMedavarapu/pythonICP6/blob/master/output/2.JPG)

We converted all columns to 2 dimensional array using PCA as shown below

![](https://github.com/SumanthMedavarapu/pythonICP6/blob/master/output/3.JPG)

After finding PCA,we applied K means algorithm to it by passing no of clusters as 3, and then find the Silhouette score.Silhouette score is defined from range [-1,1]. 

![](https://github.com/SumanthMedavarapu/pythonICP6/blob/master/output/4.JPG)



All scores are togetherly displayed here.We can observe below after applying feature scaling and pca ,Silhouette score got decreased after applying kmeans algorithm to it

![](https://github.com/SumanthMedavarapu/pythonICP6/blob/master/output/6.JPG)

Visualize Results Three Clusters are visualized in three different colours below

![](https://github.com/SumanthMedavarapu/pythonICP6/blob/master/output/7.JPG)
