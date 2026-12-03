---
url: https://docs.comfy.org/ru/specs/nodedef_json/
title: JSON \u043e\u043f\u0440\u0435\u0434\u0435\u043b\u0435\u043d\u0438\u044f \u0443\u0437\u043b\u0430 - ComfyUI
method: scrapling+scrapegraph
fetched_at: 2026-12-03T08:49:23.103193+00:00
---

# JSON определения узла - ComfyUI

> Source: https://docs.comfy.org/ru/specs/nodedef_json/

## На этой странице

Наверх

  * v2.0 (последняя версия)



Определения узлов

# JSON определения узла

Копировать страницуКопировать страницу

JSON-схема для узла ComfyUI.

Копировать страницуКопировать страницу

JSON определения узла задаётся с помощью [JSON Schema](https://json-schema.org/). Изменения этой схемы обсуждаются в [репозитории rfcs](https://github.com/comfy-org/rfcs).

## v2.0 (последняя версия)

Node Definition v2.0
    
    
    {
      "$ref": "#/definitions/ComfyNodeDefV2",
      "definitions": {
        "ComfyNodeDefV2": {
          "type": "object",
          "properties": {
            "inputs": {
              "type": "object",
              "additionalProperties": {
                "anyOf": [
                  {
                    "type": "object",
                    "properties": {
                      "default": {
                        "anyOf": [
                          {
                            "type": "number"
                          },
                          {
                            "type": "array",
                            "items": {
                              "type": "number"
                            }
                          }
                        ]
                      },
                      "defaultInput": {
                        "type": "boolean"
                      },
                      "forceInput": {
                        "type": "boolean"
                      },
                      "tooltip": {
                        "type": "string"
                      },
                      "hidden": {
                        "type": "boolean"
                      },
                      "advanced": {
                        "type": "boolean"
                      },
                      "rawLink": {
                        "type": "boolean"
                      },
                      "lazy": {
                        "type": "boolean"
                      },
                      "min": {
                        "type": "number"
                      },
                      "max": {
                        "type": "number"
                      },
                      "step": {
                        "type": "number"
                      },
                      "display": {
                        "type": "string",
                        "enum": [
                          "slider",
                          "number",
                          "knob"
                        ]
                      },
                      "control_after_generate": {
                        "type": "boolean"
                      },
                      "type": {
                        "type": "string",
                        "const": "INT"
                      },
                      "name": {
                        "type": "string"
                      },
                      "isOptional": {
                        "type": "boolean"
                      }
                    },
                    "required": [
                      "type",
                      "name"
                    ],
                    "additionalProperties": true
                  },
                  {
                    "type": "object",
                    "properties": {
                      "default": {
                        "anyOf": [
                          {
                            "type": "number"
                          },
                          {
                            "type": "array",
                            "items": {
                              "type": "number"
                            }
                          }
                        ]
                      },
                      "defaultInput": {
                        "type": "boolean"
                      },
                      "forceInput": {
                        "type": "boolean"
                      },
                      "tooltip": {
                        "type": "string"
                      },
                      "hidden": {
                        "type": "boolean"
                      },
                      "advanced": {
                        "type": "boolean"
                      },
                      "rawLink": {
                        "type": "boolean"
                      },
                      "lazy": {
                        "type": "boolean"
                      },
                      "min": {
                        "type": "number"
                      },
                      "max": {
                        "type": "number"
                      },
                      "step": {
                        "type": "number"
                      },
                      "display": {
                        "type": "string",
                        "enum": [
                          "slider",
                          "number",
                          "knob"
                        ]
                      },
                      "round": {
                        "anyOf": [
                          {
                            "type": "number"
                          },
                          {
                            "type": "boolean",
                            "const": false
                          }
                        ]
                      },
                      "type": {
                        "type": "string",
                        "const": "FLOAT"
                      },
                      "name": {
                        "type": "string"
                      },
                      "isOptional": {
                        "type": "boolean"
                      }
                    },
                    "required": [
                      "type",
                      "name"
                    ],
                    "additionalProperties": true
                  },
                  {
                    "type": "object",
                    "properties": {
                      "default": {
                        "type": "boolean"
                      },
                      "defaultInput": {
                        "type": "boolean"
                      },
                      "forceInput": {
                        "type": "boolean"
                      },
                      "tooltip": {
                        "type": "string"
                      },
                      "hidden": {
                        "type": "boolean"
                      },
                      "advanced": {
                        "type": "boolean"
                      },
                      "rawLink": {
                        "type": "boolean"
                      },
                      "lazy": {
                        "type": "boolean"
                      },
                      "label_on": {
                        "type": "string"
                      },
                      "label_off": {
                        "type": "string"
                      },
                      "type": {
                        "type": "string",
                        "const": "BOOLEAN"
                      },
                      "name": {
                        "type": "string"
                      },
                      "isOptional": {
                        "type": "boolean"
                      }
                    },
                    "required": [
                      "type",
                      "name"
                    ],
                    "additionalProperties": true
                  },
                  {
                    "type": "object",
                    "properties": {
                      "default": {
                        "type": "string"
                      },
                      "defaultInput": {
                        "type": "boolean"
                      },
                      "forceInput": {
                        "type": "boolean"
                      },
                      "tooltip": {
                        "type": "string"
                      },
                      "hidden": {
                        "type": "boolean"
                      },
                      "advanced": {
                        "type": "boolean"
                      },
                      "rawLink": {
                        "type": "boolean"
                      },
                      "lazy": {
                        "type": "boolean"
                      },
                      "multiline": {
                        "type": "boolean"
                      },
                      "dynamicPrompts": {
                        "type": "boolean"
                      },
                      "defaultVal": {
                        "type": "string"
                      },
                      "placeholder": {
                        "type": "string"
                      },
                      "type": {
                        "type": "string",
                        "const": "STRING"
                      },
                      "name": {
                        "type": "string"
                      },
                      "isOptional": {
                        "type": "boolean"
                      }
                    },
                    "required": [
                      "type",
                      "name"
                    ],
                    "additionalProperties": true
                  },
                  {
                    "type": "object",
                    "properties": {
                      "default": {},
                      "defaultInput": {
                        "type": "boolean"
                      },
                      "forceInput": {
                        "type": "boolean"
                      },
                      "tooltip": {
                        "type": "string"
                      },
                      "hidden": {
                        "type": "boolean"
                      },
                      "advanced": {
                        "type": "boolean"
                      },
                      "rawLink": {
                        "type": "boolean"
                      },
                      "lazy": {
                        "type": "boolean"
                      },
                      "control_after_generate": {
                        "type": "boolean"
                      },
                      "image_upload": {
                        "type": "boolean"
                      },
                      "image_folder": {
                        "type": "string",
                        "enum": [
                          "input",
                          "output",
                          "temp"
                        ]
                      },
                      "allow_batch": {
                        "type": "boolean"
                      },
                      "video_upload": {
                        "type": "boolean"
                      },
                      "remote": {
                        "type": "object",
                        "properties": {
                          "route": {
                            "anyOf": [
                              {
                                "type": "string",
                                "format": "uri"
                              },
                              {
                                "type": "string",
                                "pattern": "^\\/"
                              }
                            ]
                          },
                          "refresh": {
                            "anyOf": [
                              {
                                "type": "number",
                                "minimum": -9007199254740991,
                                "maximum": 9007199254740991
                              },
                              {
                                "type": "number",
                                "maximum": 9007199254740991,
                                "minimum": -9007199254740991
                              }
                            ]
                          },
                          "response_key": {
                            "type": "string"
                          },
                          "query_params": {
                            "type": "object",
                            "additionalProperties": {
                              "type": "string"
                            }
                          },
                          "refresh_button": {
                            "type": "boolean"
                          },
                          "control_after_refresh": {
                            "type": "string",
                            "enum": [
                              "first",
                              "last"
                            ]
                          },
                          "timeout": {
                            "type": "number",
                            "minimum": 0
                          },
                          "max_retries": {
                            "type": "number",
                            "minimum": 0
                          }
                        },
                        "required": [
                          "route"
                        ],
                        "additionalProperties": false
                      },
                      "options": {
                        "type": "array",
                        "items": {
                          "type": [
                            "string",
                            "number"
                          ]
                        }
                      },
                      "type": {
                        "type": "string",
                        "const": "COMBO"
                      },
                      "name": {
                        "type": "string"
                      },
                      "isOptional": {
                        "type": "boolean"
                      }
                    },
                    "required": [
                      "type",
                      "name"
                    ],
                    "additionalProperties": true
                  },
                  {
                    "type": "object",
                    "properties": {
                      "default": {},
                      "defaultInput": {
                        "type": "boolean"
                      },
                      "forceInput": {
                        "type": "boolean"
                      },
                      "tooltip": {
                        "type": "string"
                      },
                      "hidden": {
                        "type": "boolean"
                      },
                      "advanced": {
                        "type": "boolean"
                      },
                      "rawLink": {
                        "type": "boolean"
                      },
                      "lazy": {
                        "type": "boolean"
                      },
                      "type": {
                        "type": "string"
                      },
                      "name": {
                        "type": "string"
                      },
                      "isOptional": {
                        "type": "boolean"
                      }
                    },
                    "required": [
                      "type",
                      "name"
                    ],
                    "additionalProperties": true
                  }
                ]
              }
            },
            "outputs": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "index": {
                    "type": "number"
                  },
                  "name": {
                    "type": "string"
                  },
                  "type": {
                    "type": "string"
                  },
                  "is_list": {
                    "type": "boolean"
                  },
                  "options": {
                    "type": "array"
                  },
                  "tooltip": {
                    "type": "string"
                  }
                },
                "required": [
                  "index",
                  "name",
                  "type",
                  "is_list"
                ],
                "additionalProperties": false
              }
            },
            "hidden": {
              "type": "object",
              "additionalProperties": {}
            },
            "name": {
              "type": "string"
            },
            "display_name": {
              "type": "string"
            },
            "description": {
              "type": "string"
            },
            "category": {
              "type": "string"
            },
            "output_node": {
              "type": "boolean"
            },
            "python_module": {
              "type": "string"
            },
            "deprecated": {
              "type": "boolean"
            },
            "experimental": {
              "type": "boolean"
            }
          },
          "required": [
            "inputs",
            "outputs",
            "name",
            "display_name",
            "description",
            "category",
            "output_node",
            "python_module"
          ],
          "additionalProperties": false
        }
      },
      "$schema": "http://json-schema.org/draft-07/schema#"
    }
    

Была ли эта страница полезной?

ДаНет

[Предложить правки](https://github.com/comfy-org/docs/edit/main/ru/specs/nodedef_json.mdx)[Поднять вопрос](https://github.com/comfy-org/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/ru/specs/nodedef_json)

[JSON рабочего процесса 0.4](https://docs.comfy.org/ru/specs/workflow_json_0.4)[Определение узла JSON 1.0](https://docs.comfy.org/ru/specs/nodedef_json_1_0)
