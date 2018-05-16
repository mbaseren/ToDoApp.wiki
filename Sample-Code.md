Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aenean maximus imperdiet nunc, vel tincidunt libero malesuada ut. Phasellus nulla felis, eleifend ut cursus in, tincidunt dictum leo. Sed vitae mollis leo, a luctus diam. Cras quis risus urna. Praesent imperdiet mi magna, vel facilisis turpis auctor eget. Nulla id neque a neque blandit cursus a ut magna. Donec aliquet iaculis ante ultrices porta.

```
    [Table("Categories")]
    public class Category : MyEntityBase
    {
        [DisplayName("Kategori"), 
            Required(ErrorMessage ="{0} alanı gereklidir."), 
            StringLength(50, ErrorMessage = "{0} alanı max. {1} karakter içermeli.")]
        public string Title { get; set; }

        [DisplayName("Açıklama"), 
            StringLength(150, ErrorMessage = "{0} alanı max. {1} karakter içermeli.")]
        public string Description { get; set; }

        public virtual List<Note> Notes { get; set; }

        public Category()
        {
            Notes = new List<Note>();
        }
    }
```