**Visualization** is a DSL of Ekylibre ERP which permits to display maps with wanted options and content:
* Map backgrounds (OpenStreetMap, ESRI...)
* Stackable overlay layers (OpenWeather)
* Data layers with legends (simple, choropleth, categories, bubble, path..) with tooltip
* Controls (zoom, scale, fullscreen, search...)

# How to use it
Visualization is a view helper so you can call it in your views only. Example:
```haml
= visualization do |v|
  - v.serie :main, main_serie
  - v.background "Esri.WorldImagery"
  - v.background "OpenStreetMap.HOT"
  - v.background "Thunderforest.Landscape"
  - v.bubbles :available_water_capacity_per_area, :main, label: "RU m³/ha"
  - v.choropleth :organic_matter_concentration, :main, hidden: true, label: "Matière organique"
  - v.categories :soil_nature, :main
  - v.control :zoom
  - v.control :scale
  - v.control :fullscreen
  - v.control :layer_selector
```

# Technical aspect
The implementation is made over [Leaflet](http://leafletjs.com/) which is an open-source JS library to build light-weight maps and compatible with mobile terminals.

Leaflet is incorporated in Ekylibre ERP within `vendor/assets/javascripts/`. The Leaflet plugins are stored in `vendor/assets/javascripts/leaflet/`.

**Note:** Leaflet has been [hacked](https://github.com/ekylibre/erp/blob/master/vendor/assets/javascripts/leaflet.js.erb#L3442) to permit use of Rails Asset Pipeline for markers. It explain that JS is an .js.erb file.

Leaflet files are called from `app/assets/javascripts/application.js`: 
```javascript
//= require leaflet
//= require leaflet/<plugin>
```
Classical used plugins are:
* _draw_ to draw shapes (circles, markers, polygons, lines) on map
* _fullscreen_ to use map in full screen mode (HTML5)
* _providers_ to get map backgrounds