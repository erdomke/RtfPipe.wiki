# Getting Started

Below is a simple example of converting an RTF string to an HTML string. 

> NOTE: When using this in .Net Core, be sure to include the NuGet package `System.Text.Encoding.CodePages`.
> Also call the line marked in the region before calling any functions in the library.

```csharp
#if NETCORE
  // Add a reference to the NuGet package System.Text.Encoding.CodePages for .Net core only
  Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);
#endif
var html = Rtf.ToHtml(rtf);
```

## Custom image conversion

This example assumes you have access to the .Net Framework System.Drawing library.

```csharp
var html = Rtf.ToHtml(rtf, new RtfHtmlSettings() {
  ImageUriGetter = picture => {
    if (picture.Type is EmfBlip || picture.Type is WmMetafile)
    {
      using (var source = new MemoryStream(picture.Bytes))
      using (var dest = new MemoryStream())
      {
        var bmp = new System.Drawing.Bitmap(source);
        bmp.Save(dest, System.Drawing.Imaging.ImageFormat.Png);
        return "data:image/png;base64," + Convert.ToBase64String(dest.ToArray());
      }
    }
    return "data:" + picture.MimeType() + ";base64," + Convert.ToBase64String(picture.Bytes);
  }
});
```

# API

<a name='RtfPipe_Rtf'></a>
## Rtf Class
Convert a Rich Text Format (RTF) document to HTML  
```csharp
public static class Rtf
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; Rtf  
### Methods
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_RtfPipe_RtfHtmlSettings)'></a>
## Rtf.ToHtml(RtfSource, RtfHtmlSettings) Method
Convert a Rich Text Format (RTF) document to an HTML string  
```csharp
public static string ToHtml(RtfPipe.RtfSource source, RtfPipe.RtfHtmlSettings settings=null);
```
#### Parameters
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_RtfPipe_RtfHtmlSettings)_source'></a>
`source` [RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')  
The source RTF document (either a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String'), [System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader'), or [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream'))
  
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_RtfPipe_RtfHtmlSettings)_settings'></a>
`settings` [RtfHtmlSettings](#RtfPipe_RtfHtmlSettings 'RtfPipe.RtfHtmlSettings')  
The settings used in the HTML rendering
  
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
An HTML string that can be used to render the RTF
  
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_System_IO_TextWriter_RtfPipe_RtfHtmlSettings)'></a>
## Rtf.ToHtml(RtfSource, TextWriter, RtfHtmlSettings) Method
Convert a Rich Text Format (RTF) document to HTML  
```csharp
public static void ToHtml(RtfPipe.RtfSource source, System.IO.TextWriter writer, RtfPipe.RtfHtmlSettings settings=null);
```
#### Parameters
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_System_IO_TextWriter_RtfPipe_RtfHtmlSettings)_source'></a>
`source` [RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')  
The source RTF document (either a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String'), [System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader'), or [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream'))
  
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_System_IO_TextWriter_RtfPipe_RtfHtmlSettings)_writer'></a>
`writer` [System.IO.TextWriter](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextWriter 'System.IO.TextWriter')  
[System.IO.TextWriter](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextWriter 'System.IO.TextWriter') that the HTML will be written to
  
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_System_IO_TextWriter_RtfPipe_RtfHtmlSettings)_settings'></a>
`settings` [RtfHtmlSettings](#RtfPipe_RtfHtmlSettings 'RtfPipe.RtfHtmlSettings')  
The settings used in the HTML rendering
  
  
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_System_Xml_XmlWriter_RtfPipe_RtfHtmlSettings)'></a>
## Rtf.ToHtml(RtfSource, XmlWriter, RtfHtmlSettings) Method
Convert a Rich Text Format (RTF) document to HTML  
```csharp
public static void ToHtml(RtfPipe.RtfSource source, System.Xml.XmlWriter writer, RtfPipe.RtfHtmlSettings settings=null);
```
#### Parameters
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_System_Xml_XmlWriter_RtfPipe_RtfHtmlSettings)_source'></a>
`source` [RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')  
The source RTF document (either a [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String'), [System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader'), or [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream'))
  
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_System_Xml_XmlWriter_RtfPipe_RtfHtmlSettings)_writer'></a>
`writer` [System.Xml.XmlWriter](https://docs.microsoft.com/en-us/dotnet/api/System.Xml.XmlWriter 'System.Xml.XmlWriter')  
[System.Xml.XmlWriter](https://docs.microsoft.com/en-us/dotnet/api/System.Xml.XmlWriter 'System.Xml.XmlWriter') that the HTML will be written to
  
<a name='RtfPipe_Rtf_ToHtml(RtfPipe_RtfSource_System_Xml_XmlWriter_RtfPipe_RtfHtmlSettings)_settings'></a>
`settings` [RtfHtmlSettings](#RtfPipe_RtfHtmlSettings 'RtfPipe.RtfHtmlSettings')  
The settings used in the HTML rendering
  
### Example
This overload can be used for creating a document that can be further manipulated  
```csharp
var doc = new XDocument();  
using (var writer = doc.CreateWriter())  
{  
  Rtf.ToHtml(rtf, writer);  
}
```
  
  
<a name='RtfPipe_RtfHtmlSettings'></a>
## RtfHtmlSettings Class
Settings used when converting RTF to HTML  
```csharp
public class RtfHtmlSettings : RtfPipe.HtmlWriterSettings
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [HtmlWriterSettings](#RtfPipe_HtmlWriterSettings 'RtfPipe.HtmlWriterSettings') &#129106; RtfHtmlSettings  
### Constructors
<a name='RtfPipe_RtfHtmlSettings_RtfHtmlSettings()'></a>
## RtfHtmlSettings.RtfHtmlSettings() Constructor
Create a new [RtfHtmlSettings](#RtfPipe_RtfHtmlSettings 'RtfPipe.RtfHtmlSettings') object  
```csharp
public RtfHtmlSettings();
```
  
### Properties
<a name='RtfPipe_RtfHtmlSettings_AttachmentRenderer'></a>
## RtfHtmlSettings.AttachmentRenderer Property
Callback used when building the HTML to render an e-mail attachment  
```csharp
public System.Action<int,System.Xml.XmlWriter> AttachmentRenderer { get; set; }
```
#### Property Value
[System.Action&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Int32](https://docs.microsoft.com/en-us/dotnet/api/System.Int32 'System.Int32')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')[System.Xml.XmlWriter](https://docs.microsoft.com/en-us/dotnet/api/System.Xml.XmlWriter 'System.Xml.XmlWriter')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Action-2 'System.Action`2')
  
<a name='RtfPipe_RtfHtmlSettings_ElementTags'></a>
## RtfHtmlSettings.ElementTags Property
Mapping of HTML tags to use for various document element types  
```csharp
public System.Collections.Generic.Dictionary<RtfPipe.Model.ElementType,RtfPipe.Model.HtmlTag> ElementTags { get; }
```
#### Property Value
[System.Collections.Generic.Dictionary&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[RtfPipe.Model.ElementType](https://docs.microsoft.com/en-us/dotnet/api/RtfPipe.Model.ElementType 'RtfPipe.Model.ElementType')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')[RtfPipe.Model.HtmlTag](https://docs.microsoft.com/en-us/dotnet/api/RtfPipe.Model.HtmlTag 'RtfPipe.Model.HtmlTag')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.Dictionary-2 'System.Collections.Generic.Dictionary`2')
  
<a name='RtfPipe_RtfHtmlSettings_ImageUriGetter'></a>
## RtfHtmlSettings.ImageUriGetter Property
Callback used to get the URI for a picture stored in RTF. This could be   
a data URI that contains the binary data of the picture, or a link to  
an external file.  
```csharp
public System.Func<RtfPipe.Picture,string> ImageUriGetter { get; set; }
```
#### Property Value
[System.Func&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[Picture](#RtfPipe_Picture 'RtfPipe.Picture')[,](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Func-2 'System.Func`2')
  
  
<a name='RtfPipe_RtfSource'></a>
## RtfSource Class
Represents a source of RTF content. It auto-converts from either a   
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String'), [System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader'), or [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream').  
Using a [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') is preferred as an RTF file can switch binary  
encodings in the middle of a file  
```csharp
public class RtfSource
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; RtfSource  
### Constructors
<a name='RtfPipe_RtfSource_RtfSource(System_IO_TextReader)'></a>
## RtfSource.RtfSource(TextReader) Constructor
Create an RTF source from a reader  
```csharp
public RtfSource(System.IO.TextReader reader);
```
#### Parameters
<a name='RtfPipe_RtfSource_RtfSource(System_IO_TextReader)_reader'></a>
`reader` [System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader')  
The [System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader') to use
  
  
### Properties
<a name='RtfPipe_RtfSource_Reader'></a>
## RtfSource.Reader Property
A reader used to read text from the source  
```csharp
public System.IO.TextReader Reader { get; }
```
#### Property Value
[System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader')
  
### Operators
<a name='RtfPipe_RtfSource_op_ImplicitRtfPipe_RtfSource(string)'></a>
## RtfSource.implicit operator RtfSource(string) Operator
Implicitly convert strings containing RTF content to an [RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')
```csharp
public static RtfPipe.RtfSource implicit operator RtfSource(string value);
```
#### Parameters
<a name='RtfPipe_RtfSource_op_ImplicitRtfPipe_RtfSource(string)_value'></a>
`value` [System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String')  
RTF content
  
#### Returns
[RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')  
  
<a name='RtfPipe_RtfSource_op_ImplicitRtfPipe_RtfSource(System_IO_Stream)'></a>
## RtfSource.implicit operator RtfSource(Stream) Operator
Implicitly convert a [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream') containing RTF content to an [RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')
```csharp
public static RtfPipe.RtfSource implicit operator RtfSource(System.IO.Stream value);
```
#### Parameters
<a name='RtfPipe_RtfSource_op_ImplicitRtfPipe_RtfSource(System_IO_Stream)_value'></a>
`value` [System.IO.Stream](https://docs.microsoft.com/en-us/dotnet/api/System.IO.Stream 'System.IO.Stream')  
RTF content
  
#### Returns
[RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')  
  
<a name='RtfPipe_RtfSource_op_ImplicitRtfPipe_RtfSource(System_IO_TextReader)'></a>
## RtfSource.implicit operator RtfSource(TextReader) Operator
Implicitly convert a [System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader') containing RTF content to an [RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')
```csharp
public static RtfPipe.RtfSource implicit operator RtfSource(System.IO.TextReader value);
```
#### Parameters
<a name='RtfPipe_RtfSource_op_ImplicitRtfPipe_RtfSource(System_IO_TextReader)_value'></a>
`value` [System.IO.TextReader](https://docs.microsoft.com/en-us/dotnet/api/System.IO.TextReader 'System.IO.TextReader')  
RTF content
  
#### Returns
[RtfSource](#RtfPipe_RtfSource 'RtfPipe.RtfSource')  

<a name='RtfPipe_Picture'></a>
## Picture Class
A picture store in a RTF document  
```csharp
public class Picture : RtfPipe.Model.Node
```

Inheritance [System.Object](https://docs.microsoft.com/en-us/dotnet/api/System.Object 'System.Object') &#129106; [Node](#RtfPipe_Model_Node 'RtfPipe.Model.Node') &#129106; Picture  
### Constructors
<a name='RtfPipe_Picture_Picture(RtfPipe_Group)'></a>
## Picture.Picture(Group) Constructor
Create a new [Picture](#RtfPipe_Picture 'RtfPipe.Picture') object  
```csharp
public Picture(RtfPipe.Group group);
```
#### Parameters
<a name='RtfPipe_Picture_Picture(RtfPipe_Group)_group'></a>
`group` [RtfPipe.Group](https://docs.microsoft.com/en-us/dotnet/api/RtfPipe.Group 'RtfPipe.Group')  
An RTF token group
  
  
### Properties
<a name='RtfPipe_Picture_Attributes'></a>
## Picture.Attributes Property
Control tokens stored in the RTF document  
```csharp
public System.Collections.Generic.IEnumerable<RtfPipe.IToken> Attributes { get; }
```
#### Property Value
[System.Collections.Generic.IEnumerable&lt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')[RtfPipe.IToken](https://docs.microsoft.com/en-us/dotnet/api/RtfPipe.IToken 'RtfPipe.IToken')[&gt;](https://docs.microsoft.com/en-us/dotnet/api/System.Collections.Generic.IEnumerable-1 'System.Collections.Generic.IEnumerable`1')
  
<a name='RtfPipe_Picture_Bytes'></a>
## Picture.Bytes Property
The binary data describing the picture  
```csharp
public byte[] Bytes { get; }
```
#### Property Value
[System.Byte](https://docs.microsoft.com/en-us/dotnet/api/System.Byte 'System.Byte')[[]](https://docs.microsoft.com/en-us/dotnet/api/System.Array 'System.Array')
  
<a name='RtfPipe_Picture_Height'></a>
## Picture.Height Property
The rendered height of the picture  
```csharp
public RtfPipe.UnitValue Height { get; }
```
#### Property Value
[UnitValue](#RtfPipe_UnitValue 'RtfPipe.UnitValue')
  
<a name='RtfPipe_Picture_Type'></a>
## Picture.Type Property
The picture format  
```csharp
public RtfPipe.IToken Type { get; }
```
#### Property Value
[RtfPipe.IToken](https://docs.microsoft.com/en-us/dotnet/api/RtfPipe.IToken 'RtfPipe.IToken')
  
<a name='RtfPipe_Picture_Width'></a>
## Picture.Width Property
The rendered width of the picture  
```csharp
public RtfPipe.UnitValue Width { get; }
```
#### Property Value
[UnitValue](#RtfPipe_UnitValue 'RtfPipe.UnitValue')
  
### Methods
<a name='RtfPipe_Picture_MimeType()'></a>
## Picture.MimeType() Method
The MIME type of the picture  
```csharp
public string MimeType();
```
#### Returns
[System.String](https://docs.microsoft.com/en-us/dotnet/api/System.String 'System.String') 