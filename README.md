# ol-react

React components and helpers for composing [OpenLayers](https://openlayers.org/) maps. OpenLayers provides the map engine; this project connects its map, layers, sources, controls, interactions, and overlays to React components so they can be arranged in a React tree.

For a working application built with these wrappers, see the [Route to Roots example](https://github.com/hrushikesh1999/route-to-roots). That project demonstrates a map with switchable base layers, map controls, and feature information.

## What’s included

- **Map context and viewport:** `MapProvider` shares an existing OpenLayers `Map`; `OlMap` attaches it to the page and supports zoom, center, sizing, and single-click callbacks.
- **Layers:** `TileLayer` and `VectorLayer` add and remove OpenLayers layers with the React lifecycle. `Layers` groups layer components.
- **Sources:** helper functions for OpenStreetMap, XYZ tiles, WMS tiles, and vector data.
- **Controls:** a `FullScreenControl` and a `Controls` grouping component.
- **Interactions:** React wrappers for drawing, modifying, and selecting features.
- **Overlays and styles:** an `Overlay` component for React content on the map and a small set of default feature styles.

## Requirements

Use this project in a React application with OpenLayers installed. The example below uses React, TypeScript, and OpenLayers; include OpenLayers’ stylesheet in your application:

```ts
import "ol/ol.css";
```

> **Package status:** this repository currently contains the source under `src/`, but does not include a root `package.json`, build configuration, or root-level export file. As a result, it is not currently installable from npm as a packaged library. The imports below show the source layout in this repository; adjust paths if you consume the source from another project.

## Quick start

Create the OpenLayers map and pass it to `MapProvider`. `OlMap` supplies its target element; add layer and control components as children.

```tsx
import { useMemo } from "react";
import Map from "ol/Map";
import View from "ol/View";
import { fromLonLat } from "ol/proj";

import MapProvider from "./src/MapProvider";
import OlMap from "./src/map";
import { Layers, TileLayer } from "./src/layers";
import { osm } from "./src/source";

export function MapView() {
  const map = useMemo(
    () =>
      new Map({
        controls: [],
        layers: [],
        view: new View({
          center: fromLonLat([-98, 39]),
          zoom: 4,
        }),
      }),
    [],
  );

  return (
    <MapProvider map={map}>
      <OlMap height="600px">
        <Layers>
          <TileLayer initialSource={osm()} />
        </Layers>
      </OlMap>
    </MapProvider>
  );
}
```

The map must be created by your application and passed to `MapProvider`. Create it once (for example, with `useMemo`) rather than recreating it on every render. The `OlMap` component sets and clears the OpenLayers target as it mounts and unmounts.

## API overview

### Map

| Export | Purpose |
| --- | --- |
| `MapProvider` (default from `src/MapProvider`) | Provides an OpenLayers `Map` to descendant components. Takes a required `map` prop. |
| `OlMap` (default from `src/map`) | Map target element. Optional props: `zoom`, `center`, `height` (defaults to `"80vh"`), and `onSingleClick`. |

`OlMap` expects to be rendered inside `MapProvider`. Its `center` is an OpenLayers coordinate, so use `fromLonLat` when starting with longitude and latitude.

### Layers and sources

| Export | Purpose |
| --- | --- |
| `Layers` | Groups layer components in the React tree. |
| `TileLayer` | Adds a tile layer. Accepts `initialSource`, optional `source`, `visible`, and `zIndex`. |
| `VectorLayer` | Adds a vector layer. Requires `source`; also accepts `style`, `zIndex`, `properties`, and `onceChange` (called with the source extent after its first change). |
| `osm()` | Creates an OpenLayers OpenStreetMap tile source. |
| `xyz(options)` | Creates an XYZ tile source. Options include `url`, `attributions`, and `maxZoom`. |
| `tileWms(options)` | Creates a WMS tile source. Requires `url` and `params`; also accepts `serverType` and `transition`. |
| `vector(options)` | Creates a vector source. Options include `features`, `url`, `format`, and `wrapX`. |

Source helpers are exported from `src/source`. Layer components are exported from `src/layers`.

```tsx
import { Layers, TileLayer, VectorLayer } from "./src/layers";
import { osm, vector, xyz, tileWms } from "./src/source";
import styles from "./src/features/styles";

<Layers>
  <TileLayer initialSource={osm()} />
  <VectorLayer source={vector({ url: "/data/features.geojson" })} style={styles.Polygon} />
</Layers>
```

Use the source constructor that matches your service and configure its URL, format, and parameters as required by OpenLayers and that service.

### Controls, interactions, and overlays

- `Controls` groups controls in the component tree; `FullScreenControl` adds the OpenLayers full-screen control. Both are exported from `src/controls`.
- `Draw` accepts a required geometry `type`, plus optional `style`, `geometryFunction`, `condition`, `source`, `active`, `drawstart`, and `drawend` props.
- `Modify` requires an OpenLayers feature `Collection` and an `onModifyEnd` callback.
- `Select` requires an OpenLayers `Select` interaction instance; `onFeatureSelect` receives its selection event.
- `Overlay` renders its children in an OpenLayers overlay. It accepts `id`, `offset`, `position`, `positioning`, `stopEvent`, `insertFirst`, and `style`.

Interactions and overlays are available from their respective source files under `src/interactions` and `src/overlay`. These components need to be descendants of `MapProvider`.

## Example application

See [hrushikesh1999/route-to-roots](https://github.com/hrushikesh1999/route-to-roots) for a larger application example. Its source includes a copy of the `olReact` wrappers in `src/library/olReact`; use the project as an illustration of arranging map components in an application rather than as an npm installation example.

## Development

This checkout does not currently define package scripts or a build/test workflow. To try the components, use them from a React application with React and OpenLayers dependencies configured.
