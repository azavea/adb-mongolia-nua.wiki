# CartoCSS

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
    	<div class="quartile" style="background-color:#fee5d9"></div>
    	<div class="quartile" style="background-color:#fcae91"></div>
    	<div class="quartile" style="background-color:#fb6a4a"></div>
    	<div class="quartile" style="background-color:#de2d26"></div>
    	<div class="quartile" style="background-color:#a50f15"></div>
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

