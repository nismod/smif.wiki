Suggest aiming for a consistent style in our `__init__.py` files:

- include a substantial module-level docstring (several paragraphs and examples if necessary, smif.model is a good example)
- do not include any classes or functions
- import anything from adjacent modules that should be exposed directly on the subpackage and define __all__ = [...] (see smif.data_layer for example)
