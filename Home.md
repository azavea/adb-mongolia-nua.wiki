# CartoCSS
Templates for CSS used in cartographic elements.

## Aimags

    #aimags{
      polygon-opacity: 0;
      line-color: #000000;
      line-width: 0.5;
      line-opacity: 1;
    }

## Soums
### CSS

    #soums{
      polygon-fill: #F1EEF6;
      polygon-opacity: 0.8;
      line-color: #FFFFFF;
      line-width: 0.5;
      line-opacity: 1;
    }

### Infowindow

    <div class="cartodb-popup white v2">
      <a href="#close" class="cartodb-popup-close-button close">x</a>
      <div class="cartodb-popup-content-wrapper">
      <h3 style="margin-left: -15px; margin-right: -15px;background:#1975ba;margin-top: -15px; padding: 10px;width:auto; margin-bottom:10px">{{aimag}}: {{soum}}</h3>
        <div class="cartodb-popup-content">
          <p style="font-family:Lato; font-size:25px">{{pop14}}</p>
          <h4 style="font-family: Lato; color:black">Population, 2014</h4>
          <p style="font-family:Lato;">
            <a href="/#!/data/{{soumcode}}">View Report</a>
          </p>
        </div>
      </div>
      <div class="cartodb-popup-tip-container"></div>
    </div>

### Legend

    <div class='cartodb-legend density'>	
    <ul>
    	<li class="min" style="font-family: Lato; font-weight: bold; font-size:small">
    		Population, 2014
    	</li>
    	<li class="graph leg" style="border-radius: 0; border: none">
    	<div class="colors" style="padding-bottom: 0px">
    	<div class="quartile" style="opacity: 1;background-color:#fee5d9"></div>
    	<div class="quartile" style="opacity: 1;background-color:#fcae91"></div>
    	<div class="quartile" style="opacity: 1;background-color:#fb6a4a"></div>
    	<div class="quartile" style="opacity: 1;background-color:#de2d26"></div>
    	<div class="quartile" style="opacity: 1;background-color:#a50f15"></div>
    	</div>
    	</li>
          <p style="margin-top: 3px; margin-bottom: 0px; font-family: Lato; font-size: small">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2,000&nbsp;&nbsp;&nbsp;&nbsp;2,500&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3,300
    &nbsp;&nbsp;&nbsp;5,000</p>
    </ul>
    </div>
## Clusters

    #clusters{
      polygon-opacity: 0;
      line-color: #000000;
      line-width: 2.5;
      line-opacity: 0.8;
      polygon-pattern-file: url(http://com.cartodb.users-assets.production.s3.amazonaws.com/patterns/diagonal_1px_med.png);
      polygon-pattern-opacity: 0.4;
    }

## Settlements
### CSS
    #settlements{
      marker-fill-opacity: 0.9;
      marker-line-color: #FFF;
      marker-line-width: 1;
      marker-line-opacity: 1;
      marker-placement: point;
      marker-type: ellipse;
      marker-width: 6;
      marker-fill: #000000;
      marker-allow-overlap: true;
    }

    #settlements::labels {
      text-name: [cty_name2];
      text-face-name: 'Old Standard TT Italic';
      text-size: 12;
      text-label-position-tolerance: 0;
      text-fill: #000;
      text-halo-fill: #FFF;
      text-halo-radius: 1.5;
      text-dy: -4;
      text-allow-overlap: true;
      text-placement: point;
      text-placement-type: simple;
      text-placements: 'S';
      [zoom > 6]{
        text-size: 16;
      }
    }
    
    #settlements::labels [name2='Ulaanbaatar']{
      text-name: [cty_name2];
      text-face-name: 'Old Standard TT Italic';
      text-size: 18;
      text-label-position-tolerance: 0;
      text-fill: #000;
      text-halo-fill: #FFF;
      text-halo-radius: 1.5;
      text-dy: -6;
      text-allow-overlap: true;
      text-placement: point;
      text-placement-type: dummy;
      [zoom > 6]{
         text-size: 20;
      }
    }

## Khoroos

### Infowindows

    <div class="cartodb-popup v2 white v2">
      <a href="#close" class="cartodb-popup-close-button close">x</a>
      <div class="cartodb-popup-content-wrapper">
      <h3 style="margin-left: -15px; margin-right: -15px;background:#1975ba;margin-top: -15px; padding: 10px;width:auto; margin-bottom:10px">Ulaanbaatar: {{eng}}</h3>
        <div class="cartodb-popup-content" style="display: inline-block">
          <p style="font-family:Lato; font-size:25px">{{pop_2015}}
          <h4 style="font-family: Lato; color:black">Population, 2015</h4><br></div><div class="cartodb-popup-content" style="display: inline-block">
           <p style="font-family:Lato; font-size:25px">{{pop_2011}}</p>      <h4 style="font-family: Lato; color:black">Population, 2011</h4><br></div>
           <p style="font-family:Lato; font-size:25px">{{pch1115}}%</p>
          <h4 style="font-family: Lato; color:black">Population Change, 2011-2015</h4><br>
          <p style="font-family:Lato;">
            <a href="/#!/data/{{soumcode}}">View Report</a>
          </p>
        </div>
      </div>
      <div class="cartodb-popup-tip-container"></div>
    </div>

# Rounding numeric fields

    UPDATE khoroos
    SET pch1115 =
    (SELECT ROUND(CAST(pch1115 as numeric),1))