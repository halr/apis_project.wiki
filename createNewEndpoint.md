# Creating a new API Endpoint
Adding a new [REST API Endpoint](endpoints) in Django involves a number of steps.

1. Define the [Model](https://docs.djangoproject.com/en/3.0/topics/db/models/) in *models.py*
```python
class Spam(BaseModel):
    """Canned cooked pork

    :param ham: cured pork and also some text
    :type ham: CharField
    :param eggs: Number of eggs used 
    :type eggs: IntegerField
    """

    ham =  models.CharField(max_length=80)
    eggs = models.IntegerField()

    def __str__(self):
        return ("{} {})".format(self.ham,  self.eggs))
```
2. Create a Serializer for the model in *serializers.py*
```python
class SpamSerializer(serializers.ModelSerializer):
    class Meta:
        model = Spam
        fields = '__all__'
```
3. Create views in *views.py*
```python
class SpamList(generics.ListAPIView):
    queryset = Spam.objects.all()
    serializer_class = SpamSerializer

class SpamDetail(generics.RetrieveAPIView):
    queryset = Spam.objects.all()
    serializer_class = SpamSerializer
```
4. Add the URL paths to the views in *urls.py*
```python
path('spam/', views.SpamList.as_view()),
path('spam/<int:pk>/', views.SpamDetail.as_view()),
```
5. Register the model on the Admin Site in *admin.py*
```python
admin.site.register(Spam)
```
6. Spam, spam, spam, spam.