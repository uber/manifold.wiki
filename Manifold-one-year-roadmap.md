**Publish date: 08/15/2019; last modified at: 02/22/2020**

**Time scope: 02/2020 - 02/2021**

Features:
- Support more model types
  - √ ~~Regression~~
  - √ ~~Binary classification~~
  - [P1] [Multi-class classification](https://github.com/uber/manifold/issues/115)
  - [P2] Ranking / recommendation model types
- Support more feature types
  - √ ~~Numeric feature~~
  - √ ~~Categorical feature~~
  - √ ~~Geospatial feature~~
  - [P2] Image feature
  - [P2] Textual feature
- Advanced data slicing logic
  - [P0] [Allow customizing per-instance model performance metric](https://github.com/uber/manifold/issues/105)
  - [P0] [Allow customizing data segmentation column(s)](https://github.com/uber/manifold/issues/20)
    - √ ~~Automatic segmentation by all model performance scores~~
    - √ ~~Manual segmentation by feature value~~
    - [p1][Segmentation by difference between models' performance](https://github.com/uber/manifold/issues/114)
    - √ ~~Allowing picking single / multiple models' performance for automatic segmentation~~
- Architecture improvement for performance, scalability and flexibility
  - √ ~~Allow data joining to support customized or derived model comparison metrics~~
  - [P1] [Use async instead of sync for intensive data computation](https://github.com/uber/manifold/issues/8)
  - [P2] Support tensor-based internal data representation
- Metadata user customization
  - [P0] [Allow users to change model names](https://github.com/uber/manifold/issues/116)
  - [P1] [Allow users to monitor and change feature types](https://github.com/uber/manifold/issues/117)
- Platform integration
  - √ ~~Integration with Jupyter notebook~~
    - √ ~~Support dataframe / numpy array data type~~
  - [P2] Integration with Tensorboard
- User experience and user education
  - √ ~~Add in-UI documentation~~
  - [P0] [Improve error messages for input data](https://github.com/uber/manifold/issues/106)
  - [P0] [Add on-screen tooltips](https://github.com/uber/manifold/issues/118)
  - [P1] [Create practical examples using public datasets](https://github.com/uber/manifold/issues/119)
- Visualization innovation
  - [P2] [Clearer visual encoding for heatmap overlays in geo-spatial data](https://github.com/uber/manifold/issues/36)
- Explorative topics
  - [P1] Ways to surface bias as well as variance for selected data slice (currently we focus on bias)
  - [P1] Ways to surface conditional feature distribution for selected data slice (currently only absolute feature distribution is shown)

