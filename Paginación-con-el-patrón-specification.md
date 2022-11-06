El patrón specification nos permite definir el criterio que queremos que cumpla un objeto, o un conjunto de objetos, independientemente de cómo estén éstos construidos y del mecanismo que se utilice para obtenerlos.

![image](https://user-images.githubusercontent.com/49702007/200197840-57ffc89d-60ca-4607-b5aa-7d0622c2f83f.png)

# Configuraciones a nivel de aplication
A este nivel se debe de configurar los siguientes archivos genéricos en el directorio Specifications

### ISpecification
>````
>    public interface ISpecification<T>
>    {
>        Expression<Func<T, bool>> Criteria { get; }
>        List<Expression<Func<T, object>>> Includes { get; }
>        Expression<Func<T, object>> OrderBy { get; }
>        Expression<Func<T, object>> OrderByDesc { get; }
>        int Take { get; }
>        int Skip { get; }
>        bool IsPagingEnable { get; }
>    }
>````

### BaseSpecification
>````
>public class BaseSpecification<T> : ISpecification<T>
>    {
>        public BaseSpecification(Expression<Func<T, bool>> criteria)
>        {
>            Criteria = criteria;
>        }
>        public Expression<Func<T, bool>> Criteria { get; }
>
>        public List<Expression<Func<T, object>>> Includes { get; } = new List<Expression<Func<T, object>>>();
>
>        public Expression<Func<T, object>> OrderBy { get; private set; }
>
>        public Expression<Func<T, object>> OrderByDesc { get; private set; }
>
>        public int Take { get; private set; }
>
>        public int Skip { get; private set; }
>
>        public bool IsPagingEnable { get; private set; }
>
>
>        protected void AddInclude(Expression<Func<T, object>> includeExpression)
>        {
>            Includes.Add(includeExpression);
>        }
>
>        protected void AddOrderBy(Expression<Func<T, object>> orderByExpression)
>        {
>            OrderBy = orderByExpression;
>        }
>
>        protected void AddOrderByDesc(Expression<Func<T, object>> orderByExpression)
>        {
>            OrderByDesc = orderByExpression;
>        }
>
>        protected void ApplyPaging(int skip, int take)
>        {
>            Skip = skip;
>            Take = take;
>            IsPagingEnable = true;
>        }
>
>    }
>
>````

### SpecificationParams
>````
>    public abstract class SpecificationParams
>    {
>        private const int maxPageSize = 50;
>        private int pageSize = 3;
>        
>        public string? Sort { get; set; }
>        public string? Search { get; set; }
>        public int PageIndex { get; set; } = 1;
>
>
>        public int PageSize { 
>            get => pageSize; 
>            set => pageSize = (value > maxPageSize) ? maxPageSize : value; 
>        }
>
>    }
>````

# Configuración de paginación a nivel de entidad
Para esta documentación vamos a tomar de ejemplo la entidad de POST

![image](https://user-images.githubusercontent.com/49702007/200198278-5f9c316e-ac45-4a3c-bb25-6a1131322c80.png)

### PostForCountingSpecification
>````
>    public class PostForCountingSpecification : BaseSpecification<Post>
>    {
>        public PostForCountingSpecification(PostPaginationSettingsParams settingsParams)
>            : base(
>                    x => string.IsNullOrEmpty(settingsParams.Search) ||
>                    x.Title!.Contains(settingsParams.Search)
>                  )
>        {
>
>        }
>    }
>
>````

### PostPaginationSettingsParams
>````
>    public class PostPaginationSettingsParams : SpecificationParams
>    {
>    }
>````

### PostSpecification
>````
> public class PostSpecification : BaseSpecification<Post>
>    {
>        public PostSpecification(PostPaginationSettingsParams settingsParams) :
>            base(
>                    x => string.IsNullOrEmpty(settingsParams.Search) ||
>                    x.Title!.Contains(settingsParams.Search)
>                )
>        {
>            ApplyPaging(settingsParams.PageSize * (settingsParams.PageIndex - 1), settingsParams.PageSize);
>
>            if (!string.IsNullOrEmpty(settingsParams.Sort))
>            {
>                switch (settingsParams.Sort)
>                {
>                    case "titleAsc":
>                        AddOrderBy(x => x.Title!);
>                        break;
>
>                    case "titleDesc":
>                        AddOrderByDesc(x => x.Title!);
>                        break;
>
>                    case "categoryIdAsc":
>                        AddOrderBy(x => x.CategoryId);
>                        break;
>
>                    case "categoryIdDesc":
>                        AddOrderByDesc(x => x.CategoryId!);
>                        break;
>
>                    default:
>                        AddOrderBy(x => x.Title!);
>                        break;
>                }
>            }
>        }
>    }
>````

# Configuraciones a nivel de features

![image](https://user-images.githubusercontent.com/49702007/200198752-e38eb24f-8558-4431-9d6c-03977a29f5f7.png)

### PostVm
>````
>    public class PostVm
>    {
>        public Guid? Id { get; set; }
>        public string? Title { get; set; } 
>        public string? Descrption { get; set; }
>        public Guid? CategoryId { get; set; }
>        public ICollection<Storage>? Storages { get; set; }
>    }
>````

En este paso de debe de tener en cuenta la configuración de AutoMapper
>````
> CreateMap<Post, PostVm>().ReverseMap();
>````

### PaginationPostQuery
>````
>    public class PaginationPostQuery : PaginationBaseQuery, IRequest<PaginationResponse<PostVm>>
>    {
>    }
>
>````

### PaginationPostHandler
>````
> public class PaginationPostHandler : IRequestHandler<PaginationPostQuery, PaginationResponse<PostVm>>
>    {
>        private readonly IUnitOfWork _unitOfWork;
>        private readonly IMapper _mapper;
>
>        public PaginationPostHandler(IUnitOfWork unitOfWork, IMapper mapper)
>        {
>            _unitOfWork = unitOfWork;
>            _mapper = mapper;
>        }
>
>        public async Task<PaginationResponse<PostVm>> Handle(PaginationPostQuery request, CancellationToken cancellationToken)
>        {
>            PostPaginationSettingsParams settingsParams = new()
>            {
>                PageIndex = request.PageIndex,
>                PageSize = request.PageSize,
>                Search = request.Search,
>                Sort = request.Sort,
>                
>            };
>
>            PostSpecification spec = new PostSpecification(settingsParams);
>            IReadOnlyList<Post> posts = await _unitOfWork.Repository<Post>().GetAllWithSpec(spec);
>
>            var sepcCount = new PostForCountingSpecification(settingsParams);
>            var totalPosts = await _unitOfWork.Repository<Post>().CountAsync(sepcCount);
>            var rounded = Math.Ceiling(Convert.ToDecimal(totalPosts) / Convert.ToDecimal(request.PageSize));
>            var totalPages = Convert.ToInt32(rounded);
>
>            var data = _mapper.Map<IReadOnlyList<Post>, IReadOnlyList<PostVm>>(posts);
>            var pagination = new PaginationResponse<PostVm>()
>            {
>                Count = totalPosts,
>                Data = data,
>                PageCount = totalPages,
>                PageIndex = request.PageIndex,
>                PageSize = request.PageSize
>            };
>
>            return pagination;
>        }
>    }
>````

## Actualización de IAsyncRepository
>````
> public interface IAsyncRepository<T> where T : class
>    {
>        Task<IReadOnlyList<T>> GetAllAsync();
>        Task<IReadOnlyList<T>> GetAllAsync(string? includeString1 = null, string? includeString2 = null, string? includeString3 = null);
>        Task<IReadOnlyList<T>> GetAsync(Expression<Func<T, bool>> predicate);
>        Task<IReadOnlyList<T>> GetAsync(Expression<Func<T, bool>> predicate = null,
>            Func<IQueryable<T>, IOrderedQueryable<T>> orderBy = null, string includeString = null, bool disableTracking = true);
>        Task<IReadOnlyList<T>> GetAsync(Expression<Func<T, bool>> predicate = null,
>            Func<IQueryable<T>, IOrderedQueryable<T>> orderBy = null, List<Expression<Func<T, object>>> includes = null, bool disableTracking = true);
>        Task<T> GetByIdAsync(Guid id);
>        Task<T> AddAsync(T entity);
>        Task<T> UpdateAsync(T entity);
>        Task DeleteAsync(T entity);
>
>        void Add(T entity);
>        void Update(T entity);
>        void Delete(T entity);
>
>        Task<T> GetByIdWhithSpec(ISpecification<T> spec);
>        Task<IReadOnlyList<T>> GetAllWithSpec(ISpecification<T> spec);
>        Task<int> CountAsync(ISpecification<T> spec);
>
>    }
>````

# Configuraciones a nivel de infrastructure
A este nivel se debe de configurar el siguiente archivo genérico y actualizar el archivo RepositoryBase

![image](https://user-images.githubusercontent.com/49702007/200199534-4b647e2f-53f9-4413-9923-c16dfffb33a5.png)

### Actualización del archivo RepositoryBase
>````
> public class RepositoryBase<T> : IAsyncRepository<T> where T : BaseDomain
>    {
>        protected readonly EmpServiciosPublicosDbContext _context;
>
>        public RepositoryBase(EmpServiciosPublicosDbContext context)
>        {
>            _context = context;
>        }
>
>        public async Task<IReadOnlyList<T>> GetAllAsync()
>        {
>            return await _context.Set<T>().ToListAsync();
>        }
>
>        public async Task<IReadOnlyList<T>> GetAllAsync(string? includeString1 = null, string? includeString2 = null, string? includeString3 = null)
>        {
>            IQueryable<T> query = _context.Set<T>();
>
>            if (!string.IsNullOrWhiteSpace(includeString1))
>                query = query.Include(includeString1);
>
>            if (!string.IsNullOrWhiteSpace(includeString2))
>                query = query.Include(includeString2);
>
>            if (!string.IsNullOrWhiteSpace(includeString3))
>                query = query.Include(includeString3);
>
>            return await query.ToListAsync();
>        }
>
>        public async Task<IReadOnlyList<T>> GetAsync(Expression<Func<T, bool>> predicate) 
>        {
>            return await _context.Set<T>().Where(predicate).ToListAsync();
>        }
>
>        public async Task<IReadOnlyList<T>> GetAsync(Expression<Func<T, bool>>? predicate = null,
>            Func<IQueryable<T>, IOrderedQueryable<T>>? orderBy = null, string? includeString = null, bool disableTracking = true)
>        {
>
>            IQueryable<T> query = _context.Set<T>();
>
>            if (disableTracking)
>                query = query.AsNoTracking();
>
>            if (!string.IsNullOrWhiteSpace(includeString))
>                query = query.Include(includeString);
>
>            if (predicate != null)
>                query = query.Where(predicate);
>
>            if (orderBy != null)
>                return await orderBy(query).ToListAsync();
>
>            return await query.ToListAsync();
>
>        }
>
>        public async Task<IReadOnlyList<T>> GetAsync(Expression<Func<T, bool>>? predicate = null,
>            Func<IQueryable<T>, IOrderedQueryable<T>>? orderBy = null, List<Expression<Func<T, object>>>? includes = null, bool disableTracking = true)
>        {
>
>            IQueryable<T> query = _context.Set<T>();
>
>            if (disableTracking)
>                query = query.AsNoTracking();
>
>            if (includes != null)
>                query = includes.Aggregate(query, (current, include) => current.Include(include));
>
>            if (predicate != null)
>                query = query.Where(predicate);
>
>            if (orderBy != null)
>                return await orderBy(query).ToListAsync();
>
>            return await query.ToListAsync();
>        }
>
>        public async Task<T> GetByIdAsync(Guid id)
>        {
>            return await _context.Set<T>().FindAsync(id);
>
>        }
>
>        public async Task<T> AddAsync(T entity)
>        {
>            _ = await _context.Set<T>().AddAsync(entity);
>            return entity;
>        }
>
>        public async Task<T> UpdateAsync(T entity)
>        {
>            _context.Set<T>().Attach(entity);
>            _context.Entry(entity).State = EntityState.Modified;
>            return entity;
>        }
>
>        public async Task DeleteAsync(T entity)
>        {
>            _context.Set<T>().Remove(entity);
>        }
>
>        public void Add(T entity)
>        {
>            _context.Set<T>().Add(entity);
>        }
>
>        public void Update(T entity)
>        {
>            _context.Set<T>().Attach(entity);
>            _context.Entry(entity).State = EntityState.Modified;
>        }
>
>        public void Delete(T entity)
>        {
>            _context.Set<T>().Remove(entity);
>        }
>
>        public async Task<T> GetByIdWhithSpec(ISpecification<T> spec)
>        {
>            return await ApplySpecification(spec).FirstOrDefaultAsync();
>        }
>
>        public async Task<IReadOnlyList<T>> GetAllWithSpec(ISpecification<T> spec)
>        {
>            return await ApplySpecification(spec).ToListAsync();
>        }
>
>        public async Task<int> CountAsync(ISpecification<T> spec)
>        {
>            return await ApplySpecification(spec).CountAsync();
>        }
>
>        public IQueryable<T> ApplySpecification(ISpecification<T> spec)
>        {
>            return SpecificationEvaluator<T>.GetQuery(_context.Set<T>().AsQueryable(), spec);
>        }
>    }
>
>````

### SpecificationEvaluator
>````
> public class SpecificationEvaluator<T> where T : BaseDomain
>    {
>        public static IQueryable<T> GetQuery(IQueryable<T> inputQuery, ISpecification<T> spec)
>        {
>            if (spec.Criteria != null)
>            {
>                inputQuery = inputQuery.Where(spec.Criteria);
>            }
>
>            if (spec.OrderBy != null)
>            {
>                inputQuery = inputQuery.OrderBy(spec.OrderBy);
>            }
>
>            if (spec.OrderByDesc != null)
>            {
>                inputQuery = inputQuery.OrderBy(spec.OrderByDesc);
>            }
>
>            if (spec.IsPagingEnable)
>            {
>                inputQuery = inputQuery.Skip(spec.Skip).Take(spec.Take);
>            }
>
>            inputQuery = spec.Includes.Aggregate(inputQuery, (current, include) => current.Include(include));
>
>            return inputQuery;
>        }
>    }
>````

# Configuraciones a nivel de postController
Se debe de agregar el siguiente el endpoint
>````
>        [HttpGet("Pagination", Name = "Pagination of posts")]
>
>        [ProducesResponseType((int)HttpStatusCode.OK)]
>        public async Task<ActionResult<PaginationResponse<PostVm>>> Pagination([FromQuery] PaginationPostQuery query)
>        {
>            var result = await _mediator.Send(query);
>            return Ok(result);
>        }
>
>````