# Wykorzystane technologie i biblioteki
 
## Google Maps Android API v2

* [Maps Android API v2](https://developers.google.com/maps/documentation/android/)

* [utility library](http://googlemaps.github.io/android-maps-utils/) --> Ta biblioteka Open-source zawiera klasy, które są użyteczne dla aplikacji korzystającej z interfejsu API Google Maps

    - Markery do zaznaczania pozycji   --> [Markers](https://developers.google.com/maps/documentation/android/marker)
    - Polylines do rysowania ścieżek --> [Polylines](https://developers.google.com/maps/documentation/android/shapes#polylines),
[Polylines 2](https://developer.android.com/reference/com/google/android/gms/maps/model/Polyline.html)

## Google Maps Android Marker ClusteringUtility

* [Google Maps Android Marker ClusteringUtility]
(https://developers.google.com/maps/documentation/android/utility/marker-clustering)

## Baza danych

MongoDB - wspiera przechowywanie współrzędnych i wyszukiwanie rekordów na podstawie ich pozycji

 - [MongoDB](https://www.mongodb.org/)
 - [Mongo](https://mongodb.github.io/node-mongodb-native/api-articles/nodekoarticle1.html)
 - [GitHub](https://github.com/mongodb/mongo)

## Android Reactive Location

Biblioteka ta pozwala na zapis ostatniej znanej lokalizacji czy aktualnej lokalizacji

 - [Android-ReactiveLocation](https://github.com/mcharmas/Android-ReactiveLocation)
 


## Geocoder

Biblioteka dodająca funkcje zmiany adresu na współrzędne 

 - [Geocoding Strategies](https://developers.google.com/maps/articles/geocodestrat)
 - [Geocoding Services](https://developers.google.com/maps/documentation/javascript/geocoding)

## Marker

`      Marker marker = mMap.addMarker(new MarkerOptions()
.position(new LatLng(a, b))
.title(Name)
.snippet("Phone")
.icon(BitmapDescriptorFactory.fromResource(R.mipmap.ic_launcher)));
`

## Info window

Deklaracja zmiennych pod info window.

`   private TextView infoTitle;
    private TextView infoSnippet;
    private ViewGroup infoWindow;`


Kod odpowiadający za wyświetlanie stworzonego przez nas layoutu dla infowindow "info_window".

`
        this.infoWindow = (ViewGroup)getLayoutInflater().inflate(R.layout.info_window, null);
        this.infoTitle = (TextView)infoWindow.findViewById(R.id.title);
        this.infoSnippet = (TextView)infoWindow.findViewById(R.id.snippet);
        this.infoButton = (Button)infoWindow.findViewById(R.id.button);


        mMap.setInfoWindowAdapter(new GoogleMap.InfoWindowAdapter() {

            // Use default InfoWindow frame
            @Override
            public View getInfoWindow(Marker marker) {
                return null;
            }

            // Defines the contents of the InfoWindow
            @Override
            public View getInfoContents(Marker marker) {


                mMap.addMarker(new MarkerOptions().position(new LatLng(52.252249, 20.905533)).title("Grzesiek").snippet("Telefon 502 333 765").icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_ORANGE)));
                View grzesiek = getLayoutInflater().inflate(R.layout.grzesiek, null);




                return grzesiek;


            }


        });`


Wstępny wygląd "info_window" w XML:

`<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:gravity="center_vertical" >

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:layout_marginRight="10dp" >

        <TextView
            android:id="@+id/title"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textSize="18sp"
            android:text="Marcin" />

        <TextView
            android:id="@+id/snippet"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Telefon: 500 027 828" />

    </LinearLayout>

    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Przycisk" />

</LinearLayout>`
