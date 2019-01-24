# Welcome to the Enterprise Application Framework (Eaf) Project Wiki

Eaf is metadata framework for building persistent entity based systems like ERP, CRM, E-Commerce ....


# Workflow

## What you do
* Create entities

```C#
    public class Product
    {
        public int Id { get; set; }
        public string Code { get; set; }
        public string Barcode { get; set; }
        public bool IsActive { get; set; }
        public string SerialNumber { get; set; }
        public IList<ProductTranslation> Translations { get; set; }
    }
```
* Create multi-language metadata model
```C#
    public class ProductDescriptor : EntityDescriptor<Product>
    {
        public AttributeMetadata Id { get; set; } = new AttributeMetadata
        {
            Name = nameof(Product.Id),
            IsKey = true,
            Type = new AttributeType
            {
                DataType = AttributeDataType.Integer
            },
            Translations = new List<AttributeMetadataTranslation>
            {
                new AttributeMetadataTranslation
                {
                    Caption = "Id",
                    LanguageCode = LanguageCodes.en
                },
                new AttributeMetadataTranslation
                {
                    Caption = "Id",
                    LanguageCode = LanguageCodes.cs
                }
            }
        };

        public AttributeMetadata Code { get; set; } = new AttributeMetadata
        {
            Name = nameof(Product.Code),
            Type = new AttributeType
            {
                DataType = AttributeDataType.String,
                Length = 150
            },
            Translations = new List<AttributeMetadataTranslation>
                {
                    new AttributeMetadataTranslation
                    {
                        LanguageCode = LanguageCodes.en,
                        Caption = "Product Code"
                    },
                    new AttributeMetadataTranslation
                    {
                        LanguageCode = LanguageCodes.cs,
                        Caption = "Kód produktu"
                    }
                }
        };
```


## What Eaf Do

* Create and Migrate Database structure
* Seed Data
* Create ORM mapping

```C#
_eafDataContext.Save(product);
_eafDataContext.Delete(product);
_eafDataContext.Products.FirstOrDefault(x=>x.Code == "12345" && x.IsActive);
```

* Create Data Management UI

![](https://www.tutorialrepublic.com/snippets/designs/user-management-data-table.png)

* Create Simple Metadata Query Model

```C#
ProductMetadata.Instance
.Select(x.Id, x.Code, x.Translations.Name)
.Where(x.Code.Eq("Test")).And(x.MainCategory.Code.NotNullOrEmpty)
.OrderBy(x.MainCategory.Order);

//Linq Future (not implemented)
var products = new Query<Product>()
.Select(x=>x.Id, x.Code, x.Translations.Name)
.Where(x=>x.IsActive && x.Translations.Language == "en")
.OrderBy(x=>x.Name).ToList();

```



