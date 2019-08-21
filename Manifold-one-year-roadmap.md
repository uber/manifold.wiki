**Publish date: 08/15/2019**

**Time scope: 09/2019 - 09/2020**

Features:
- Support more model types
  - √ Regression
  - √ Binary classification
  - [P1] Multi-class classification
  - [P1] Ranking / recommendation model types
- Support more feature types
  - √ Numeric feature
  - √ Categorical feature
  - [P0] Geospatial feature
  - [P0] Temporal feature
  - [P2] Tensor feature
  - [P2] Image feature
  - [P2] Textual feature
  - [P1] Graph (node-link) feature
- Advanced data slicing logic
  - [P0] Allow customizing per-instance model performance metric
  - [P1] Allow customizing data segmentation column(s)
    - √ Automatic segmentation by all model performance scores
    - √ Manual segmentation by feature value
    - Manual segmentation by difference between models' performance
    - Automatic segmentation by difference between models' performance
    - Allowing picking single / multiple models' performance for automatic segmentation
- Architecture improvement for performance, scalability and flexibility
  - [P0] Allow data joining to support customized or derived model comparison metrics
  - [P0] Use async instead of sync for intensive data computation
  - [P1] Support tensor-based internal data representation
  - [P1] Align chart level API to enable easy development of coordinated visualization
  - [P1] Computation in non-UI thread
  - [P1] Remove unnecessary dependencies: antd, mathjs
- Metadata user customization
  - [P2] Allow users to change model names
  - [P2] Allow users to change feature types
  - [P2] Type-analyzer support
- Platform integration
  - [P0] Integration with Jupyter notebook
    - Support dataframe / numpy array data type
  - [P2] Integration with JupyterLab notebook
  - [P1] Integration with Tensorboard
  - [P2] Integration with Observable
  - [P2] Integration with Collab
- User experience and user education
  - √ Add in-UI documentation
  - [P0] Create practical examples using public datasets
  - [P0] Add on-screen tooltips


