##  **Add custom base layer to the application**
***
To add a new base layer you need to configure it into the GPBaseLayerRepository class that is located into the `$geo-platform/geoplatform-gui/core/geoplatform-configuration` module. You can look at the private methods in this class that already create different baselayer to fit the implementation that best adheres to your requirement.

I.E.: This is the code that create the customized geoSDI base layer

```java
    private Layer createGeoSdiBaseLayer() {
        WMSParams wmsParams = new WMSParams();
        wmsParams.setFormat("image/png");
        wmsParams.setLayers("Mappa_di_Base");
        wmsParams.setStyles("");
        WMSOptions wmsLayerParams = new WMSOptions();
        wmsLayerParams.setProjection(
                GPCoordinateReferenceSystem.WGS_84.getCode());
        wmsLayerParams.setTileSize(new Size(256, 256));
        Layer geoSdi = new WMS("geoSdi", "http://dpc.geosdi.org/geoserver/wms",
                wmsParams, wmsLayerParams);
        geoSdi.setIsBaseLayer(Boolean.TRUE);

        return geoSdi;
    }
```
you can add another method that realize something like this. 
At the end you need to create a new value into the BaseLayerValue enum class located into `$geo-platform/geoplatform-gui/core/geoplatform-api` specifying an alias for the new basemap.

The geo-platform base layer creation has a lazy initialization then you need to add the created base map into the baseLayerMap repository object adding your implementation into the lookupBaseLayers() method
i.e.
```java
baseLayerMap.put(BaseLayerValue.GEOSDI_BASE, new GPBaseLayerCreator() {

            @Override
            public Layer createBaseLayer() {
                return createGeoSdiBaseLayer();
            }

        });
```
replacing the `BaseLayerValue.GEOSDI_BASE` with your value and calling your creational method.