Welcome to the resttest wiki!
jax-rs


**Interface: used to get rid of annotations in implementation code.**


    @Path("/customers")
    public interface CustomerRest
    {
    @POST
    @Consumes ("application/xml")
    public Response createCustomer(InputStream is);

    @GET
    @Path("{id}")
    public StreamingOutput getCustomer(@PathParam("id") int id);
    }


    public class CustomerResourceService implements CustomerResource
    {
      public Response createCustomer(InputStream is)
      {
        //implementation
      }

      public StreamingOutput getCustomer(int id)
      {
        //implementation  
      }
    }

