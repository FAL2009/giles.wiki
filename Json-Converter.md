# usage

Use to convert a class (f.e.: Color, Matrix, ...) in a Json string.

# class:
> Type: JsonConverter \
Namespace: GILES.Serialization
# virtual:
> void WriteJson 

Example: 

                    JObject o = new JObject();

			o.Add("$type", value.GetType().AssemblyQualifiedName);	//is here float
	
			if(value is )

			{

		              o.Add("value", (float)value);

			}

			o.WriteTo(writer, serializer.Converters.ToArray());`
> object ReadJson 

Example: 

                   //Covert to a float
                   JObject o = JObject.Load(reader);
                   return (float) o.GetValue("value");
> bool CanConvert

Example:

                  //Not needed in every class
                  //Example is from the color converter
                  return typeof(UnityEngine.Color).IsAssignableFrom(objectType);