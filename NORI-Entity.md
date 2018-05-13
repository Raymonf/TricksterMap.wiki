A NORI entity is an object from a NRI file. It is called an "ad" internally, which makes sense if you think about it (because they were likely originally used to show "advertisement" or promotional images on maps).

The object position is defined as a point object with an ID, X position, and Y position set.

For the object to be rendered by the client, you'll need to modify the table called `ADActorInfo` in libconfig:

```xml
<ROW>
    <ID>46</ID>
    <ZoneId>148</ZoneId>
    <SpotId>19</SpotId>
    <FileName><![CDATA[data\map\BGAD\ad_board_017.nri]]></FileName>
</ROW>
```

The column called `SpotId` is the point object's ID.