# Helix

ClojureScript optimizado para el desarrollo moderno con React.


```clojure
(ns my-app.core
  (:require [helix.core :refer [defnc $]]
            [helix.hooks :as hooks]
            [helix.dom :as d]
            ["react-dom" :as rdom]))

;; define componentes usando la macro `defnc`
(defnc greeting
  "Un componente que saluda a un usuario."
  [{:keys [name]}]
  ;; usa helix.dom para crear elementos del DOM
  (d/div "Hola, " (d/strong name) "!"))

(defnc app []
  (let [[state set-state] (hooks/use-state {:name "Helix User"})]
    (d/div
     (d/h1 "¡Bienvenido!")
      ;; crea elementos a partir de componentes
      ($ greeting {:name (:name state)})
      (d/input {:value (:name state)
                :on-change #(set-state assoc :name (.. % -target -value))}))))

;; inicia tu aplicación con tu renderizador de React favorito
(rdom/render ($ app) (js/document.getElementById "app"))
```

## Instalación

[![Clojars Project](https://img.shields.io/clojars/v/lilactown/helix.svg)](https://clojars.org/lilactown/helix)

Instala la última versión desde clojars en tu proyecto.

Una versión de "react" y "react-refresh" debería instalarse automáticamente;
instala la versión correspondiente de tu renderizador favorito (por ejemplo, "react-dom").

### shadow-cljs y npm

Durante el desarrollo, querrás emitir código ES6 hasta que los [polyfills se gestionen
de otra manera](https://github.com/thheller/shadow-cljs/issues/709). Puedes
hacerlo pasando una configuración de compilador de desarrollo:

```clojure
;; shadow-cljs.edn
{,,,
 :builds 
 {:app
 {,,,
  :dev {:compiler-options {:output-feature-set :es6}}}}}
```

Las compilaciones de lanzamiento deberían poder emitir hasta ES3.

### shadow-cljs y react-native

Consulta [React Native](./docs/react-native.md).

### lein-cljsbuild / figwheel-main / CLJS sin procesar

Usa [CLJSJS](https://github.com/cljsjs/packages/tree/master/react) o empaqueta
react tú mismo usando webpack, asegurándote de que se proporcione con el nombre `"react"`.

## Documentación

Consulta la documentación con formato en [![cljdoc badge](https://cljdoc.org/badge/lilactown/helix)](https://cljdoc.org/d/lilactown/helix/CURRENT)


- [Por qué Helix](./docs/motivation.md)
- [Creación de componentes](./docs/creating-components.md)
  - [Props](./docs/creating-components.md#props)
  - [Interoperabilidad](./docs/creating-components.md#interop)
  - [Componentes de orden superior](./docs/creating-components.md#higher-order-components)
  - [Componentes de clase](./docs/creating-components.md#class-components) (en desarrollo)
- [Creación de elementos](./docs/creating-elements.md)
  - [Macro $](./docs/creating-elements.md#-macro)
    - [Elementos nativos y props](./docs/creating-elements.md#native-elements-and-props)
    - [Props dinámicas](./docs/creating-elements.md#dynamic-props)
  - [`helix.dom`](./docs/creating-elements.md#helixdom)
  - [Otras herramientas útiles](./docs/creating-elements.md#other-helpful-tools)
    - [Fragmentos](./docs/creating-elements.md#fragments)
    - [Proveedores de contexto](./docs/creating-elements.md#context-providers)
    - [Límites de Suspense](./docs/creating-elements.md#suspense-boundaries)
    - [Creación dinámica de elementos](./docs/creating-elements.md#creating-elements-dynamically)
    - [Funciones de fábrica](./docs/creating-elements.md#factory-functions)
- [Hooks](./docs/hooks.md)
  - [Mantenimiento del estado](./docs/hooks.md#maintaining-state)
    - [Reducers](./docs/hooks.md#reducers)
    - [Refs](./docs/hooks.md#refs)
  - [Realización de efectos secundarios](./docs/hooks.md#doing-side-effects)
  - [Optimizaciones](./docs/hooks.md#optimizations)
  - [Otros misceláneos](./docs/hooks.md#other-miscellaneous)
- [Experimentos](./docs/experiments.md)
  - [Definir como función de fábrica](./docs/experiments.md#define-as-factory-function)
  - [Detectar uso inválido de hooks](./docs/experiments.md#detect-invalid-hooks-usage)
  - [Fast Refresh](./docs/experiments.md#fast-refresh)
- [Consejos profesionales](./docs/pro-tips.md)
  - [Memoización de componentes](./docs/pro-tips.md#memoizing-components)
  - [No uses comparaciones profundas (deep equals)](./docs/pro-tips.md#dont-use-deep-equals)
  - [Crear una macro personalizada](./docs/pro-tips.md#create-a-custom-macro)
- [Preguntas frecuentes](./docs/faq.md)
  - [¿Y qué hay de hx?](./docs/faq.md#what-about-hx)
  - [¿Y qué hay de hiccup?](./docs/faq.md#what-about-hiccup)
- [React Native](./docs/react-native.md)


Otros recursos:

- [Canal de Slack #helix](https://clojurians.slack.com/archives/CRRJBCX7S) ([Regístrate en Slack aquí](http://clojurians.net))
- [Ejemplo de TodoMVC](https://github.com/Lokeh/helix-todo-mvc)


## Licencia

Copyright © 2020 Will Acton

Distribuido bajo la licencia EPL 2.0
